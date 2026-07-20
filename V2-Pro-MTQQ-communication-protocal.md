<head></head>
<h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Driver MQTT JSON API v1</h1>

<p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">
The V2 PRO supports an MQTT protocol for pose telemetry, map and localization state publishing, control operations (map switching, relocalization, mapping, calibration), asynchronous task result notifications, and map/heatmap file download.</p>

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">

<h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Table of Contents</h2>

<ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#1-architecture">Architecture</a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#2-driver-configuration">Driver Configuration</a><ul>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#21-broker-deployment">Broker Deployment</a></li></ul></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#3-topics">Topics</a></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#4-request--response">Request &amp; Response</a></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#5-query-interfaces">Query Interfaces</a><ul>
<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#51-poseget"><code>pose.get</code></a></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#52-stateget"><code>state.get</code></a></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#53-systemversionget"><code>system.version.get</code></a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#54-mapcurrentget"><code>map.current.get</code></a></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#55-maplist"><code>map.list</code></a></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#56-taskresultget"><code>task.result.get</code></a></li></ul></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#6-control-interfaces">Control Interfaces</a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#7-state--event-topics">State &amp; Event Topics</a><ul>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#71-availability">Availability</a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#72-current-map">Current Map</a></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#73-localization-state">Localization State</a></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#74-mapping-state">Mapping State</a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#75-storage-state">Storage State</a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#76-error-events">Error Events</a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#77-imu">IMU</a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#78-async-task-result">Async Task Result</a></li></ul></li>

<li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#8-file-download">File Download</a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#9-error-codes">Error Codes</a></li><li><a href="https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#10-usage-examples">Usage Examples</a></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">1. Architecture</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The MQTT Broker is the server; both the Driver and client applications are MQTT clients. It is recommended to deploy Mosquitto on the robot itself: the Driver connects to<span class="Apple-converted-space"> </span><code>127.0.0.1:1883</code>, and clients connect to port 1883 on the robot's IP. The Broker may also be deployed on a customer server, as long as both the robot and the client can reach it. The Driver does not implement a Broker itself and does not listen on a custom MQTT service port.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The Driver uses a Last Will message. After an unexpected disconnect, the Broker updates the retained<span class="Apple-converted-space"> </span><code>availability</code><span class="Apple-converted-space"> </span>state to<span class="Apple-converted-space"> </span><code>offline</code>.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">2. Driver Configuration</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The current module only instantiates the first entry in the Driver configuration list, typically<span class="Apple-converted-space"> </span><code>[Driver1]</code>; MQTT configuration must be written in this section:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-ini">[Driver1]
mqtt.enabled=true
mqtt.host=127.0.0.1
mqtt.port=1883
mqtt.robot_id=robot-001
mqtt.topic_prefix=hontai/v1/robots
mqtt.client_id=hontai-driver-robot-001
mqtt.username=driver-robot-001
mqtt.password=CHANGE_ME
mqtt.qos=1
mqtt.allow_control=false
mqtt.allow_file_download=false
mqtt.max_payload_bytes=1048576
mqtt.file_chunk_bytes=49152
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Configuration reference:</p>
Setting | Description | Default
-- | -- | --
mqtt.enabled | Whether the MQTT JSON API is enabled | false
mqtt.host | Broker address | none
mqtt.port | Broker port | 1883
mqtt.robot_id | Robot ID used in topics; letters, digits, _, - only | none
mqtt.topic_prefix | Topic prefix | hontai/v1/robots
mqtt.client_id | Driver's MQTT client ID; must be globally unique | auto-generated
mqtt.username | Account the Driver uses to connect to the Broker | empty
mqtt.password | Password the Driver uses to connect to the Broker; only used when username is non-empty | empty
mqtt.qos | QoS for request subscriptions, responses, and file chunks, clamped to 0..2 at startup; state and event topics are fixed at QoS 1 | 1
mqtt.allow_control | Whether map switching, relocalization, mapping, map deletion, and calibration are allowed | false
mqtt.allow_file_download | Whether map and heatmap downloads are allowed | false
mqtt.max_payload_bytes | Maximum bytes per request, clamped to 1024..4194304 at startup | 1048576
mqtt.file_chunk_bytes | Raw chunk size for file download, clamped to 1024..131072 at startup | 49152

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">10. Usage Examples</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Subscribe to pose:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-bash">mosquitto_sub -h ROBOT_IP -u CUSTOMER_USER -P CUSTOMER_PASSWORD -q 1 \
  -t 'hontai/v1/robots/robot-001/telemetry/pose' -v
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Subscribe to responses:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-bash">mosquitto_sub -h ROBOT_IP -u CUSTOMER_USER -P CUSTOMER_PASSWORD -q 1 \
  -t 'hontai/v1/robots/robot-001/responses/customer-a' -v
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Query the map list:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-bash">mosquitto_pub -h ROBOT_IP \
  -u CUSTOMER_USER -P CUSTOMER_PASSWORD \
  -q 1 \
  -t 'hontai/v1/robots/robot-001/requests/customer-a/map.list' \
  -m '{"schema":"hontai.request.v1","request_id":"map-list-001","params":{}}'
</code></pre># Driver MQTT JSON API v1

The V2 PRO supports an MQTT protocol for pose telemetry, map and localization state publishing, control operations (map switching, relocalization, mapping, calibration), asynchronous task result notifications, and map/heatmap file download.

---

## Table of Contents

1. [[Architecture](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#1-architecture)](#1-architecture)
2. [[Driver Configuration](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#2-driver-configuration)](#2-driver-configuration)
   * [[Broker Deployment](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#21-broker-deployment)](#21-broker-deployment)
3. [[Topics](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#3-topics)](#3-topics)
4. [[Request & Response](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#4-request--response)](#4-request--response)
5. [[Query Interfaces](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#5-query-interfaces)](#5-query-interfaces)
   * [`[pose.get](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#51-poseget)`](#51-poseget)
   * [`[state.get](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#52-stateget)`](#52-stateget)
   * [`[system.version.get](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#53-systemversionget)`](#53-systemversionget)
   * [`[map.current.get](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#54-mapcurrentget)`](#54-mapcurrentget)
   * [`[map.list](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#55-maplist)`](#55-maplist)
   * [`[task.result.get](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#56-taskresultget)`](#56-taskresultget)
6. [[Control Interfaces](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#6-control-interfaces)](#6-control-interfaces)
7. [[State & Event Topics](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#7-state--event-topics)](#7-state--event-topics)
   * [[Availability](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#71-availability)](#71-availability)
   * [[Current Map](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#72-current-map)](#72-current-map)
   * [[Localization State](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#73-localization-state)](#73-localization-state)
   * [[Mapping State](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#74-mapping-state)](#74-mapping-state)
   * [[Storage State](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#75-storage-state)](#75-storage-state)
   * [[Error Events](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#76-error-events)](#76-error-events)
   * [[IMU](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#77-imu)](#77-imu)
   * [[Async Task Result](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#78-async-task-result)](#78-async-task-result)
8. [[File Download](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#8-file-download)](#8-file-download)
9. [[Error Codes](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#9-error-codes)](#9-error-codes)
10. [[Usage Examples](https://claude.ai/cowork/local_ce2e6228-47eb-4482-9433-b124201da309#10-usage-examples)](#10-usage-examples)

---

## 1. Architecture

The MQTT Broker is the server; both the Driver and client applications are MQTT clients. It is recommended to deploy Mosquitto on the robot itself: the Driver connects to `127.0.0.1:1883`, and clients connect to port 1883 on the robot's IP. The Broker may also be deployed on a customer server, as long as both the robot and the client can reach it. The Driver does not implement a Broker itself and does not listen on a custom MQTT service port.

The Driver uses a Last Will message. After an unexpected disconnect, the Broker updates the retained `availability` state to `offline`.

---

## 2. Driver Configuration

The current module only instantiates the first entry in the Driver configuration list, typically `[Driver1]`; MQTT configuration must be written in this section:

```ini
[Driver1]
mqtt.enabled=true
mqtt.host=127.0.0.1
mqtt.port=1883
mqtt.robot_id=robot-001
mqtt.topic_prefix=hontai/v1/robots
mqtt.client_id=hontai-driver-robot-001
mqtt.username=driver-robot-001
mqtt.password=CHANGE_ME
mqtt.qos=1
mqtt.allow_control=false
mqtt.allow_file_download=false
mqtt.max_payload_bytes=1048576
mqtt.file_chunk_bytes=49152
```

Configuration reference:

| Setting | Description | Default |
| --- | --- | --- |
| `mqtt.enabled` | Whether the MQTT JSON API is enabled | `false` |
| `mqtt.host` | Broker address | none |
| `mqtt.port` | Broker port | `1883` |
| `mqtt.robot_id` | Robot ID used in topics; letters, digits, `_`, `-` only | none |
| `mqtt.topic_prefix` | Topic prefix | `hontai/v1/robots` |
| `mqtt.client_id` | Driver's MQTT client ID; must be globally unique | auto-generated |
| `mqtt.username` | Account the Driver uses to connect to the Broker | empty |
| `mqtt.password` | Password the Driver uses to connect to the Broker; only used when username is non-empty | empty |
| `mqtt.qos` | QoS for request subscriptions, responses, and file chunks, clamped to `0..2` at startup; state and event topics are fixed at QoS 1 | `1` |
| `mqtt.allow_control` | Whether map switching, relocalization, mapping, map deletion, and calibration are allowed | `false` |
| `mqtt.allow_file_download` | Whether map and heatmap downloads are allowed | `false` |
| `mqtt.max_payload_bytes` | Maximum bytes per request, clamped to `1024..4194304` at startup | `1048576` |
| `mqtt.file_chunk_bytes` | Raw chunk size for file download, clamped to `1024..131072` at startup | `49152` |

### 2.1 Broker Deployment

When deployed locally on the robot, Mosquitto runs as a persistent system service, and the Driver only connects to it as a client. Minimal example configuration:

```conf
listener 1883 0.0.0.0
allow_anonymous false
password_file /etc/mosquitto/passwd
acl_file /etc/mosquitto/acl
persistence true
```

Production deployments must configure a dedicated account, password, and the ACL described below, and should only expose the port on the robot's business network interface and within firewall-permitted subnets. The current Driver only implements plaintext MQTT 3.1.1 and has no TLS configuration option, so it must only be used on a trusted, isolated network; deployment across untrusted networks requires separately extending the Driver's certificate and TLS connection support first.

---

## 3. Topics

This document uses the following root topic:

```text
{base} = {mqtt.topic_prefix}/{mqtt.robot_id}
```

For example: `hontai/v1/robots/robot-001`.

| Topic | Direction | QoS | Retain |
| --- | --- | ---: | ---: |
| `{base}/availability` | Driver -> client | 1 | yes |
| `{base}/telemetry/pose` | Driver -> client | 1 | yes |
| `{base}/telemetry/imu` | Driver -> client | 0 | no |
| `{base}/state/localization` | Driver -> client | 1 | yes |
| `{base}/state/map` | Driver -> client | 1 | yes |
| `{base}/state/mapping` | Driver -> client | 1 | yes |
| `{base}/state/storage` | Driver -> client | 1 | yes |
| `{base}/events/errors` | Driver -> client | 1 | no |
| `{base}/events/task_result/{client_id}` | Driver -> client | 1 | no |
| `{base}/requests/{client_id}/{operation}` | client -> Driver | configured value | no |
| `{base}/responses/{client_id}` | Driver -> client | configured value | no |
| `{base}/transfers/download/{client_id}/{transfer_id}/#` | Driver -> client | configured value | no |

`client_id` may only be 1 to 64 characters of letters, digits, `_`, `-`. Clients must subscribe to their own response and task-result topics before sending requests. Requests must be published with `retain=false`; the Driver rejects retained requests replayed by the Broker at subscription time, to prevent re-executing controls such as map deletion or mapping after a restart.

The Broker ACL must restrict clients to publishing only to their own `requests/{client_id}/...`, and to subscribing only to their own `responses/{client_id}`, `events/task_result/{client_id}`, and `transfers/download/{client_id}/#`; `availability`, `state`, and `telemetry` may be opened for read access according to project permissions. `events/errors` may contain device fault information and must also be separately authorized for reading per project permissions; clients must not publish to any `events/...` topic. `client_id` is a routing identifier, not a substitute for Broker authentication.

---

## 4. Request & Response

**Request topic example**

```text
hontai/v1/robots/robot-001/requests/customer-a/pose.get
```

**Request body**

```json
{
  "schema": "hontai.request.v1",
  "request_id": "req-20260714-0001",
  "timestamp_ms": 1784012345678,
  "params": {}
}
```

`request_id` may only be 1 to 128 characters of letters, digits, `_`, `-`, matching the regular expression `^[A-Za-z0-9_-]{1,128}$`.

`schema` and `request_id` are required. `params` may be omitted; if present, it must be a JSON object. `timestamp_ms` is currently ignored as a client-supplied field; if the same request needs to be retried at QoS 1/2, the entire body, including this field, must remain byte-for-byte identical.

**Response is published to**

```text
hontai/v1/robots/robot-001/responses/customer-a
```

**Response body**

```json
{
  "schema": "hontai.response.v1",
  "request_id": "req-20260714-0001",
  "operation": "pose.get",
  "timestamp_ms": 1784012345701,
  "status": "succeeded",
  "code": 0,
  "message": "",
  "data": {}
}
```

`status` values:

- `succeeded`: a synchronous operation has completed.
- `accepted`: an asynchronous task has been accepted; `data.task_id` can be used to correlate subsequent events.
- `failed`: the request was rejected or failed during execution.

QoS 1/2 may produce duplicate messages. After a request passes pre-checks on JSON validity, schema, `request_id`, `params`, and retain flag, the Driver uses `client_id + request_id` as the idempotency key. Consistency is compared by computing a SHA-256 hash of the raw bytes of the full request body, not by semantic comparison of parsed JSON. So even if the JSON meaning is identical, any change in key order, whitespace, or `timestamp_ms` will result in `REQUEST_ID_CONFLICT`; only when the body is byte-for-byte identical and the operation matches will the original response be resent without re-executing. `task.result.get` is an exception: an identical body preserves the request identity, but the Driver re-queries and returns the latest state rather than replaying the old response. Requests that fail the pre-checks above do not consume the `request_id`, and can be retried with the same ID once corrected.

The Driver caches the most recent 256 normal responses, failure responses, or dynamic query identities that entered business processing. The following whitelisted operations enter a separate 1024-entry persistent operation cache when they succeed or are accepted: all control interfaces, `map.download`, and `map.heatmap.download`. "Persistent" here only means these entries are not quickly evicted by high-frequency queries; both caches exist only within the current Driver process, and the Driver loses this anti-duplication capability for prior requests after a restart.

While disconnected, the Driver retains the latest value for each retained topic and republishes it once request subscriptions succeed. Normal queries and failure responses use an in-process queue with a capacity of 256; when full, the oldest normal response is evicted and a warning is logged. Successful/accepted control responses, task results, and file complete/failed terminal states use a separate high-priority FIFO, which deduplicates identical topic+payload pairs. When this queue approaches 2000 entries, new persistent operations are rejected; the hard cap is 2048. When full, task/file terminal states take priority over accepted responses that can be replayed via idempotent requests. If the queue is already entirely terminal states, a new terminal state can evict the oldest task-result event, provided that result is still in the most recent 1024-entry in-process result cache, in which case it can be recovered via `task.result.get`; file complete/failed terminal states never yield their slot to task events.

Only QoS 1/2 messages wait for delivery acknowledgment and are re-queued on disconnect; QoS 0 has no delivery guarantee. These queues are cleared on process exit or restart, so high-frequency non-retained telemetry does not accumulate while offline.

---

## 5. Query Interfaces

### 5.1 `pose.get`

**Topic**
`{base}/requests/{client_id}/pose.get`

**Request Parameters**
`None`

**Response Example**

```json
{
  "schema": "hontai.pose.v1",
  "frame_id": "map",
  "map_name": "factory-a",
  "robot_uuid": "robot-uuid",
  "localized": true,
  "x": 1.235,
  "y": -0.42,
  "theta": 1.5708,
  "vx": 0.25,
  "vy": 0.0,
  "w": 0.12,
  "timestamp_ms": 1784012345678
}
```

Units: `x/y` in meters, `theta` in radians, `vx/vy` in meters/second, `w` in radians/second. The same structure is continuously published to the retained topic `telemetry/pose`, so clients generally only need to subscribe to that topic rather than polling `pose.get`.

### 5.2 `state.get`

**Topic**
`{base}/requests/{client_id}/state.get`

**Request Parameters**
`None`

**Response Example**

The `data` field returns a snapshot of the current pose, map, and localization state:

```json
{
  "pose": {
    "schema": "hontai.pose.v1",
    "frame_id": "map",
    "map_name": "factory-a",
    "robot_uuid": "robot-uuid",
    "localized": true,
    "x": 1.235,
    "y": -0.42,
    "theta": 1.5708,
    "vx": 0.25,
    "vy": 0.0,
    "w": 0.12,
    "timestamp_ms": 1784012345678
  },
  "map": {
    "map_name": "factory-a",
    "robot_uuid": "robot-uuid"
  },
  "localization": {
    "state": "located",
    "localized": true
  }
}
```

`data` itself currently has no independent schema; the outer response uses `hontai.response.v1`, and the nested pose uses `hontai.pose.v1`. The `localization.state` enum matches `state/localization`.

### 5.3 `system.version.get`

**Topic**
`{base}/requests/{client_id}/system.version.get`

**Request Parameters**
`None`

**Response Example**
Returns `data.version`.

### 5.4 `map.current.get`

**Topic**
`{base}/requests/{client_id}/map.current.get`

**Request Parameters**
`None`

**Response Example**

```json
{"map_name":"factory-a","robot_uuid":"robot-uuid"}
```

### 5.5 `map.list`

**Topic**
`{base}/requests/{client_id}/map.list`

**Request Parameters**
`None`

**Response Example**

```json
{"maps":["factory-a","factory-b"]}
```

Only returns maps that have both a `.yaml.lxmap` file and a `vismap/<map>/detail_conf.json` file.

### 5.6 `task.result.get`

**Topic**
`{base}/requests/{client_id}/task.result.get`

**Request Parameters**

| Required | Parameters | Description |
| --- | --- | --- |
| YES | `target_request_id` | Query an async task previously issued by the same `client_id` |

**Response Example**

While the task is still running:

```json
{"state":"pending","target_request_id":"reloc-001"}
```

Once the task has completed, `state` is `completed` and `result` is a full `hontai.task-result.v1` object. The Driver only caches the most recent 1024 terminal states within the current process; if not found, it returns `3004 TASK_RESULT_NOT_FOUND`. This query does not cache its own response content and can be used to poll for the latest state, but it does register the operation and body hash in the 256-entry normal request identity cache. The same query `request_id` can only re-read the latest state if the body is exactly identical; changing `target_request_id` requires a new query `request_id`. The query's own `request_id` must also differ from the `target_request_id` of the control request being queried, otherwise it conflicts with the original control request's identity and returns `1005 REQUEST_ID_CONFLICT`.

---

## 6. Control Interfaces

The following interfaces are only available when `mqtt.allow_control=true`.

| Operation | `params` | Return behavior |
| --- | --- | --- |
| `localization.relocate` | `x`, `y`, `theta` | `accepted + task_id`; final result delivered to the client's own `events/task_result/{client_id}` |
| `map.switch` | `map_name` | `accepted + task_id`; `state/map` is updated and the task result is published once complete |
| `map.delete` | `map_name` | Returns `deleted` synchronously; deleting the current map is forbidden |
| `mapping.start` | `map_name` | `accepted + task_id` |
| `mapping.stop` | none | `accepted + task_id` |
| `mapping.incremental.start` | `map_name`, must be the current map | `accepted + task_id` |
| `mapping.incremental.stop` | `map_name` | `accepted + task_id` |
| `mapping.cancel` | none | `accepted + task_id` |
| `camera.calibration.start` | none | `accepted + task_id` |
| `camera.calibration.stop` | integer `ceiling_distance_m`, range 5 to 20 | `accepted + task_id`; final result delivered to the client's own task-result topic |

Relocalization request example:

**Topic**
`{base}/requests/customer-a/localization.relocate`

`x/y` are in meters and `theta` is in radians; all three must be finite numbers, with `|x|, |y| <= 100000` and `|theta| <= 100π`.

**Request Example**

```json
{
  "schema": "hontai.request.v1",
  "request_id": "reloc-001",
  "params": {"x": 1.2, "y": 3.4, "theta": 0.5}
}
```

Map names may only be 1 to 64 characters of letters, digits, `_`, `-`; path separators and `..` are rejected.

The Driver subscribes to the framework's existing `task_result` and `map_id` business callbacks. When the framework returns a terminal state, `events/task_result/{client_id}` carries the original request's `client_id`, `request_id`, and `operation`; the map, localization, and mapping state topics are the authoritative final result for state-oriented operations. Even when there is no independent task result underneath, the Driver generates an MQTT task terminal state for mapping stop/cancel once the actual state transitions to idle.

The Driver first places the `accepted` response into the MQTT reliable queue, then dispatches the framework task from an independent business thread, so time-consuming map saves do not block MQTT keepalive or other queries. Async task watchdogs: relocalization queues for up to 5 minutes, map switching 5 minutes, mapping start 1 minute, mapping stop/cancel 30 minutes, camera calibration 10 minutes; when these watchdogs time out, `2002 TIMEOUT` is published. After a relocalization request is actually dispatched, there is an additional ~10 second localization convergence monitor; if that monitor fails, the underlying `result_code=1` is used, not `2002`.

A timeout only means the Driver did not obtain a terminal state in time; it does not mean the underlying operation was canceled. Clients must not automatically retry, and should instead query `task.result.get`, check the retained state, and confirm on the business side first. If a timeout occurs after map switching has already been dispatched, the Driver retains a pending placeholder, and subsequent map switch or map delete requests return `2001 BUSY` until the late task result arrives, the UDP map switch explicitly takes over, or the Driver restarts; if the switch timed out before it was actually dispatched, no such placeholder is retained. If the real result of an already-dispatched map switch arrives late, the Driver overwrites the in-process `2002` query cache with the real result and republishes the task-result event; clients should treat the result with the more recent `timestamp_ms` under the same `request_id` as authoritative. If confirming that another operation needs to be re-executed, a new `request_id` must be used.

Only when an equivalent UDP command passes its original busy check and successfully obtains dispatch rights does the original MQTT task receive a `2003 INVALID_STATE` failure terminal state; MQTT does not reuse the UDP protocol or UDP replies.

The framework's `task` interface is a synchronous dispatch boundary. If the downstream interface never returns, the watchdog can still generate a client-facing timeout result, but the dispatch thread continues to be occupied, new control requests return `2001 BUSY`, and module unloading also waits for that call to return; the Driver cannot safely cancel an arbitrary downstream synchronous function.

For security reasons, the following capabilities are not exposed through the client MQTT API:

- Chassis odometry injection.
- Arbitrary configuration file writes.
- Map file upload and automatic extraction.

These capabilities require a separate internal topic, Broker ACL, and secure installation process, and cannot directly reuse the existing UDP upload code.

---

## 7. State & Event Topics

### 7.1 Availability

**Topic**
`{base}/availability`

**Response Example**

```json
{
  "status": "online"
}
```

`status` is either `online` or `offline`. This topic is retained; on an unexpected disconnect, the Broker publishes the following payload based on the Driver's Last Will:

```json
{
  "status": "offline"
}
```

The `online` and `offline` payloads currently only contain `status`, with no `schema` or `timestamp_ms`. An MQTT 3.1.1 Last Will is registered statically at connection time and cannot carry the actual disconnect time; clients should use their local receive time to determine when the offline event occurred.

### 7.2 Current Map

**Topic**
`{base}/state/map`

**Response Example**

```json
{
  "schema": "hontai.map-state.v1",
  "map_name": "factory-a",
  "robot_uuid": "robot-uuid",
  "timestamp_ms": 1784012345678
}
```

### 7.3 Localization State

**Topic**
`{base}/state/localization`

**Response Example**

```json
{
  "schema": "hontai.localization-state.v1",
  "timestamp_ms": 1784012345678,
  "state": "located",
  "localized": true,
  "map_name": "factory-a"
}
```

`state` enum: `unlocated`, `locating`, `located`, `failed`.

### 7.4 Mapping State

**Topic**
`{base}/state/mapping`

**Response Example**

```json
{
  "schema": "hontai.mapping-state.v1",
  "timestamp_ms": 1784012345678,
  "state": "mapping",
  "active": true,
  "progress_percent": 62,
  "map_name": "factory-b"
}
```

`state` is either `mapping` or `idle`, and `active` is the corresponding boolean. `progress_percent` is only published when mapping progress is received, in the range `0..100`.

### 7.5 Storage State

**Topic**
`{base}/state/storage`

**Response Example**

```json
{
  "schema": "hontai.storage-state.v1",
  "used_ratio": 0.423,
  "used_percent": 42.3,
  "timestamp_ms": 1784012345678
}
```

`used_ratio` is the used-space ratio, and `used_percent` is the corresponding percentage. The retained MQTT storage state updates at most once every 30 seconds; the original UDP capacity reporting frequency is unchanged.

### 7.6 Error Events

**Topic**
`{base}/events/errors`

**Response Example**

```json
{
  "schema": "hontai.error-event.v1",
  "module": "3",
  "active": true,
  "code": "MODULE_ERROR",
  "timestamp_ms": 1784012345678
}
```

`module` is the module string reported by the framework. When `module == "0"`, `active` is `false` and `code` is `NORMAL`; for any other value, `active` is `true` and `code` is `MODULE_ERROR`. This event is not retained; Broker ACL should restrict its read access.

### 7.7 IMU

**Topic**
`{base}/telemetry/imu`

**Response Example**

```json
{
  "schema": "hontai.imu.v1",
  "angular_velocity_rps": {"x":0.0,"y":0.0,"z":0.12},
  "linear_acceleration_mps2": {"x":0.1,"y":0.0,"z":9.8},
  "sensor_timestamp_ms": 1784012345600,
  "receive_timestamp_ms": 1784012345602,
  "timestamp_ms": 1784012345603
}
```

Angular velocity is converted by the Driver from degrees/second to radians/second. The current implementation writes the SDK's raw `acc_x/y/z` values directly into `linear_acceleration_mps2`; it cannot be confirmed from the repository alone whether the source data unit is actually `g` or meters/second squared. Until this is confirmed via SDK documentation or real device data, clients must not assume the Driver has already applied a `g * 9.80665` conversion, nor should clients unilaterally multiply by `9.80665` themselves.

### 7.8 Async Task Result

**Topic**
`{base}/events/task_result/customer-a`

**Response Example**

```json
{
  "schema": "hontai.task-result.v1",
  "timestamp_ms": 1784012345678,
  "client_id": "customer-a",
  "request_id": "reloc-001",
  "operation": "localization.relocate",
  "task_id": "mqtt_relocate_10_customer-a_reloc-001",
  "success": true,
  "result_code": 0
}
```

The task ID format is `mqtt_<type>_<client_id length>_<client_id>_<request_id>`; the length field is used to eliminate cross-client-ID collisions caused by valid underscore combinations. Clients should still primarily use `client_id + request_id` from the event to correlate tasks.

Task events are QoS 1 and not retained. Clients should use a stable MQTT client ID, `cleanSession=false`, and a persistent QoS 1 subscription so the Broker can queue events on their behalf during short disconnects; clients may also call `task.result.get` after reconnecting. A Driver restart clears the result cache.

The outer request/response uses `response.code`, task events use `task_result.result_code`, and file failures use `file-failed.code`; these are three distinct enumerations, not one. The `result_code` of an underlying task may not appear in the error code table; for example, `result_code=1` for camera calibration start can still correspond to `success=true`, so clients should primarily judge task outcome by `success`.

---

## 8. File Download

Supported operations:

- `map.download`, parameter `map_name`, downloads the existing `<map_name>.zip`.
- `map.heatmap.download`, parameter `map_name`, downloads the existing `<map_name>.heatmap.png`.

`mqtt.allow_file_download=true` must be explicitly set to use the interfaces in this section.

Clients must subscribe before sending the request:

```text
{base}/transfers/download/{client_id}/{request_id}/#
```

The current protocol fixes `transfer_id == request_id`. To re-initiate the same download, a new `request_id` must be used; otherwise, the idempotency cache will only resend the original accepted response without re-executing the transfer.

`data` of the accepted response:

```json
{
  "transfer_id": "download-001",
  "file_name": "factory-a.zip",
  "content_type": "application/zip",
  "size_bytes": 4268102,
  "chunk_size_bytes": 49152,
  "chunk_count": 87,
  "checksum": "sha256",
  "checksum_available_at": "complete"
}
```

Chunk topic:

```text
hontai/v1/robots/robot-001/transfers/download/customer-a/download-001/chunks/0
```

Chunk body:

```json
{
  "schema": "hontai.file-chunk.v1",
  "request_id": "download-001",
  "transfer_id": "download-001",
  "index": 0,
  "chunk_count": 87,
  "data_base64": "...",
  "chunk_sha256": "..."
}
```

Once all chunks have been published, the Driver publishes to:

```text
hontai/v1/robots/robot-001/transfers/download/customer-a/download-001/complete
```

Completion body:

```json
{
  "schema": "hontai.file-complete.v1",
  "request_id": "download-001",
  "transfer_id": "download-001",
  "chunk_count": 87,
  "sha256": "..."
}
```

Clients should merge the Base64-decoded data by `index` and verify the SHA-256 of the complete file. The Driver reads sequentially using a single open file handle; at QoS 1/2 it waits for delivery acknowledgment before sending the next chunk, while at QoS 0 it throttles sending via the event loop. At most two downloads run concurrently.

Read or publish failures are sent to:

```text
{base}/transfers/download/{client_id}/{request_id}/failed
```

The body uses `hontai.file-failed.v1`, containing `request_id`, `transfer_id`, `status`, `code`, and `message`. A connection interruption terminates the current transfer and generates a `4002 CONNECTION_LOST` failure terminal state; this terminal state enters the in-process send queue and is typically received from the `/failed` topic above after the Driver reconnects to the Broker. Re-downloading requires a new `request_id` and receiving from chunk 0 again; reusing the old `request_id` will only hit the idempotency cache and resend the original accepted response, without starting a new file transfer.

---

## 9. Error Codes

| Code | Name | Description |
| ---: | --- | --- |
| 0 | `OK` | Success or accepted |
| 1000 | `INVALID_JSON` | Body is not a valid JSON object |
| 1001 | `INVALID_SCHEMA` | `schema` is not `hontai.request.v1` |
| 1002 | `MISSING_FIELD` | `request_id` is missing or malformed |
| 1003 | `INVALID_ARGUMENT` | Parameter missing, wrong type, or out of range |
| 1004 | `UNSUPPORTED_OPERATION` | Unsupported operation |
| 1005 | `REQUEST_ID_CONFLICT` | request_id is already in use by another request |
| 1006 | `PAYLOAD_TOO_LARGE` | Request exceeds the maximum length |
| 1007 | `PERMISSION_DENIED` | Control or download interface is not enabled |
| 1008 | `RETAINED_REQUEST_NOT_ALLOWED` | Request is a retained message replayed by the Broker and execution is forbidden |
| 2001 | `BUSY` | A relocalization, mapping, calibration, or pending map switch is already in progress and being synchronously dispatched; or concurrent downloads have reached 2, pending control operations have reached 512, or the high-priority send queue has reached 2000 |
| 2002 | `TIMEOUT` | An async task exceeded its watchdog time without reaching a terminal state; does not mean the underlying operation was canceled |
| 2003 | `INVALID_STATE` | The current state does not allow this operation, for example requesting mapping stop/cancel while not mapping |
| 3000 | `MAP_NOT_FOUND` | Map does not exist |
| 3002 | `MAP_IN_USE` | The current map cannot be deleted |
| 3003 | `FILE_NOT_FOUND` | Download file does not exist |
| 3004 | `TASK_RESULT_NOT_FOUND` | No target task exists in the current Driver process, or its terminal state has been evicted |
| 4002 | `CONNECTION_LOST` | MQTT connection was interrupted during file transfer; the failure terminal state will be sent after reconnecting |
| 5000 | `INTERNAL_ERROR` | Internal handler unavailable, or an exception occurred while dispatching the business task |
| 5001 | `IO_ERROR` | File read or delete failed |

---

## 10. Usage Examples

Subscribe to pose:

```bash
mosquitto_sub -h ROBOT_IP -u CUSTOMER_USER -P CUSTOMER_PASSWORD -q 1 \
  -t 'hontai/v1/robots/robot-001/telemetry/pose' -v
```

Subscribe to responses:

```bash
mosquitto_sub -h ROBOT_IP -u CUSTOMER_USER -P CUSTOMER_PASSWORD -q 1 \
  -t 'hontai/v1/robots/robot-001/responses/customer-a' -v
```

Query the map list:

```bash
mosquitto_pub -h ROBOT_IP \
  -u CUSTOMER_USER -P CUSTOMER_PASSWORD \
  -q 1 \
  -t 'hontai/v1/robots/robot-001/requests/customer-a/map.list' \
  -m '{"schema":"hontai.request.v1","request_id":"map-list-001","params":{}}'
```