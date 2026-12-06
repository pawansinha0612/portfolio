---
title: Your load test misses HTTP/2 HOL blocking at the TCP layer
date: 2026-12-18
summary: HTTP/2 multiplexing looks great until packet loss stalls every stream on one TCP connection. HTTP/3 fixes this with QUIC streams, but only if your client config matches production.
description: Why HTTP/2 head-of-line blocking at TCP skews load tests and how HTTP/3 QUIC streams change the game.
tags: Performance, HTTP/2, HTTP/3, k6
linkedin: |
  Your HTTP/2 load test shows p99 45 ms. Production shows 2.3 s. The difference? TCP head-of-line blocking on a single reused connection. One lost packet stalls every multiplexed stream. HTTP/3 over QUIC isolates streams so only the affected stream waits. But only if your test client matches production: max concurrent streams, initial window sizes, connection pool limits. Run a 1% packet loss stage with 100 streams per connection and watch the p99 diverge. What protocol config does your load test use today?
---
Your load test reports p99 latency of 45 ms. Production shows 2.3 seconds. The test used HTTP/1.1 with a new connection per request. Production runs HTTP/2 over a single reused connection. When a single packet drops, every multiplexed stream on that connection waits for retransmission. That is TCP head-of-line blocking and your test never saw it.

## Multiplexing changes the failure domain

HTTP/2 lets one TCP connection carry dozens of concurrent streams. The client sends frames for stream 1, stream 3, stream 7 interleaved. The server processes them in parallel and replies the same way. Throughput goes up. Connection setup cost goes down. But the failure domain widens: one lost packet blocks every in-flight stream on that connection until the TCP stack retransmits and reassembles.

TCP delivers bytes in order. If segment 4 arrives before segment 3, the receiver buffers segment 4 and waits. The application sees nothing until segment 3 arrives. In HTTP/1.1 each request uses its own connection so only that request stalls. In HTTP/2 every stream on the connection stalls. The more you multiplex, the more requests share the same fate.

## QUIC moves streams out of the transport

HTTP/3 runs over QUIC which runs over UDP. QUIC implements its own stream layer. Each stream has independent flow control and retransmission. Losing a packet for stream 3 only blocks stream 3. Streams 1, 2, 4 and 7 keep moving. The transport no longer couples unrelated requests.

This is not magic. QUIC still needs congestion control and loss recovery. But the unit of blocking is the stream not the connection. For load testing this means the tail latency distribution shifts. You stop seeing the long tail caused by one slow stream dragging down fifty others.

## Connection reuse hides the problem

Most load tools default to connection reuse. k6 reuses connections per VU. JMeter's HTTP/2 sampler reuses by default. Playwright reuses the browser connection pool. If your test runs 100 VUs each with one connection you have 100 TCP connections. Production might run 10,000 clients each with one connection. The per-connection stream count is similar but the blast radius differs.

When a packet drops in your test it affects maybe 100 streams across 100 connections. In production the same drop rate affects 10,000 streams across 10,000 connections. The aggregate impact looks similar. But if your test uses fewer connections with more streams per connection — say 10 connections with 100 streams each — one drop blocks 100 streams at once. The tail latency spikes harder.

## Client config knobs that change results

Three settings decide whether your test reflects reality.

**Max concurrent streams** — HTTP/2 `SETTINGS_MAX_CONCURRENT_STREAMS` and QUIC `max_streams_bidi`. Browsers negotiate 100. Servers often allow 1000. If your test client caps at 10 you underutilise the connection and underestimate HOL impact. If you cap at 1000 you may exceed what the server allows and get `REFUSED_STREAM` errors that look like server overload.

**Initial window sizes** — HTTP/2 `SETTINGS_INITIAL_WINDOW_SIZE` (default 65,535 bytes) and QUIC `initial_max_data` / `initial_max_stream_data`. A small window forces frequent `WINDOW_UPDATE` frames adding RTT latency. A large window lets the sender blast data but risks bufferbloat in middleboxes. Match production values or you measure a different system.

**Connection pooling limits** — k6 `http2_max_concurrent_streams` per VU, JMeter `httpclient.socket.http.max-connections`, browser `network.http.max-persistent-connections-per-server`. If production clients open 6 connections per origin and your test opens 1 you change the multiplexing factor and the HOL blocking probability.

## Detecting HOL blocking in your test data

Look for correlated latency spikes across streams on the same connection. In k6 export the `http2_stream_id` tag and plot latency by stream ID over time. A vertical band of high latency across many stream IDs at the same timestamp is a HOL event.

In Wireshark filter `http2.streamid` and `tcp.analysis.retransmission`. Count how many distinct stream IDs have frames between the lost segment and its retransmission. That number is the blast radius.

For HTTP/3 use `quic.stream_id` and `quic.packet_number`. Verify that a retransmission for stream 3 does not delay frames for stream 5. If it does your QUIC stack or server implementation has a bug.

## Worked example: packet loss impact

Assume 10 ms RTT, 1% random packet loss, 100 concurrent streams per connection.

HTTP/2: one lost packet triggers TCP retransmission timeout (RTO) of roughly 200 ms (Linux default min RTO). All 100 streams wait 200 ms. Expected added latency per request = 0.01 * 200 ms = 2 ms. But the 100 streams are correlated so the p99 sees the full 200 ms spike.

HTTP/3: same loss affects one stream. That stream waits for QUIC loss recovery (typically 1-2 RTT = 10-20 ms with FACK or RACK). The other 99 streams proceed. Expected added latency per request = 0.01 * 15 ms = 0.15 ms. The p99 barely moves.

If your test shows p99 45 ms on HTTP/2 and 44 ms on HTTP/3 you are not exercising enough loss or enough multiplexing. Dial loss to 2% and streams to 200. The gap should widen.

## Checklist for protocol-aware load tests

- [ ] Match production `SETTINGS_MAX_CONCURRENT_STREAMS` and QUIC `max_streams_bidi`
- [ ] Match initial window sizes on client and server
- [ ] Use the same connection pool size per client as production browsers or API clients
- [ ] Inject packet loss at 0.5-2% using `tc qdisc netem loss` or a chaos proxy
- [ ] Capture per-stream latency tagged by connection ID and stream ID
- [ ] Plot latency heatmap by stream ID over time to spot correlated stalls
- [ ] Compare HTTP/2 and HTTP/3 runs with identical load shape and loss profile
- [ ] Verify server `SETTINGS` frame values in the handshake match expectations

## When HTTP/2 still wins

If your traffic is low concurrency per client (under 10 streams) and loss is rare, HTTP/2 overhead is lower. QUIC adds crypto handshake cost (though 0-RTT helps) and user-space processing overhead. Some CDNs and load balancers still optimise HTTP/2 better. Test both. Do not assume HTTP/3 is faster for your workload.

## Tool specifics

k6: set `http2: true` and `http2_max_concurrent_streams: 100` in options. Use `xk6-output-influxdb` to tag `http2_stream_id`. For HTTP/3 use the `http3` extension (experimental as of k6 0.53).

JMeter: HTTP/2 sampler requires Java 11+. Set `httpclient.socket.http.max-connections` and `http2.maxStreams`. No native HTTP/3 support yet; use a QUIC-enabled reverse proxy in front.

Playwright: launches real browser so it uses the browser's HTTP/2 and HTTP/3 stack. Control via `browserType.launch({ args: ['--enable-quic', '--quic-version=h3-29'] })`. Capture network timing via `page.on('response')` and correlate `request.timing`.

## The trap of happy-path testing

A load test with zero loss and infinite bandwidth tells you nothing about protocol behaviour. The difference between HTTP/2 and HTTP/3 only appears under loss, reordering, or congestion. If your CI pipeline runs tests on a localhost loopback you will never see it. Run at least one test stage with `tc qdisc add dev eth0 root netem loss 1% delay 10ms` and compare.

Your load test is not lying. It is just running a different protocol configuration than production. Fix the config and the numbers will align.
