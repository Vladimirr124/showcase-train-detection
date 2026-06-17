# Train Detection System

> **Showcase repository** — documentation only. Source code is not published due to project confidentiality.

---

# Project Overview

Multi-camera RTSP monitoring system for railway depot infrastructure. Production system for continuous train presence detection and wagon number recognition across multiple track sections at a railway depot.

Built on industrial IP camera streams. Operates 24/7 as part of depot operational monitoring — detecting train arrival and departure, running OCR on wagon identifiers, and delivering results to downstream systems in real time.

**Scale:** multiple depots · multiple RTSP streams · 24/7 operation

---

## Business Problem

Railway depot infrastructure required continuous monitoring of train movements across multiple track sections. Manual operator monitoring did not scale:

- No unified view across multiple RTSP camera sources at the depot
- No automated detection of train arrival and departure at track sections
- No real-time OCR of wagon numbers from video feeds
- No reliable state tracking when track sections change (empty / occupied)
- No automated integration with depot operational workflows

The depot needed a production monitoring system that runs continuously without human intervention and integrates into existing railway infrastructure.

---

## Solution

Production Python application deployed as a long-running process:

1. Connects to multiple RTSP camera streams across depot infrastructure simultaneously
2. Processes video frames through a detection pipeline (frame differencing, ROI analysis, similarity scoring)
3. Runs OCR on train segments when presence is detected
4. Stores recognition results and state changes in PostgreSQL
5. Delivers real-time updates via WebSocket to downstream systems
6. Logs all events for operational monitoring and debugging

Supports virtual camera views (splitting a single RTSP stream into left/right track sections) and per-camera configuration of thresholds, reference images, and OCR zones.

---

## Architecture

```mermaid
flowchart LR
    CAM["RTSP Cameras<br/>(depot infra)"] --> CAP["Frame Capture<br/>& Preprocessing"]
    CAP --> DET["Detection Pipeline<br/>(OpenCV)"]
    DET --> OCR["OCR Engine<br/>EasyOCR · Qwen2-VL"]
    OCR --> DB[("PostgreSQL<br/>storage")]
    OCR --> WS["WebSocket<br/>(real-time)"]
    WS --> DOWN["Downstream systems"]
    HTTP["aiohttp<br/>(HTTP client)"] --> WS
```

**Key components:**

| Component | Role |
|---|---|
| RTSP Source Manager | Multi-stream capture across depot cameras, reconnection, stale frame detection |
| Frame Comparator | Reference image matching, ROI-based similarity scoring |
| Train Detector | Two-stage verification (global + rail ROI) to reduce false positives |
| OCR Module | EasyOCR, Qwen2-VL for wagon number recognition |
| Config Layer | Per-camera thresholds, clean reference images, ROI polygons |

---

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| Computer Vision | OpenCV |
| OCR | EasyOCR, Qwen2-VL |
| HTTP client | aiohttp |
| Database | PostgreSQL |
| Real-time | WebSocket |
| Video Input | RTSP (industrial IP cameras) |
| Configuration | JSON / Python config modules |
| Logging | Structured file + console logging |
| Deployment | Long-running production process |

---

## Challenges

| Challenge | Approach |
|---|---|
| **Multi-camera depot coverage** | Modular per-camera configuration, independent RTSP sources |
| **Variable lighting** | Reference image updates, adaptive thresholds per camera |
| **Single stream, dual tracks** | Virtual camera views with independent ROI and reference images |
| **False positives from motion** | Two-stage similarity check: full frame + rail-specific ROI |
| **RTSP stream instability** | Automatic reconnection, stale frame detection, online/offline status |
| **OCR accuracy on moving trains** | EasyOCR + Qwen2-VL, frame selection at optimal moment, image preprocessing |

---

## Results

- Multiple depots, multiple RTSP streams, 24/7 production operation
- Production monitoring across multiple camera sources at railway depot infrastructure
- Automated train presence detection integrated into depot operational workflow
- OCR recognition pipeline delivering wagon identifiers to downstream systems
- Real-time state delivery via WebSocket
- Modular design — new depot camera sections added without core pipeline changes

---

## Key Features

- Multi-RTSP stream processing across depot infrastructure
- Per-camera configuration (thresholds, ROI, reference images)
- Virtual views from a single physical camera (left/right track split)
- Two-stage empty/occupied verification
- OCR via EasyOCR and Qwen2-VL
- PostgreSQL storage
- WebSocket for real-time updates
- aiohttp for HTTP communication
- Structured logging with per-camera context
- Graceful handling of stream disconnections
- Hot-reload configuration support

---

## Contact

[@vladimirr124](https://t.me/vladimirr124)

**Tags:** `computer-vision` · `ocr` · `opencv` · `easyocr` · `rtsp` · `python` · `postgresql` · `websocket` · `railway` · `industrial-automation`
