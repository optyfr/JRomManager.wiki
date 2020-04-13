|                | Standalone mode | CLI mode | Server mode | Full Server mode |
|---------------:|:---------------:|:---------:|:-----------:|:----------------:|
| **Common Usage** | Graphical Desktop OS | Batch scripts | Personal server & NAS | Internet server |
| **Client Technology** | Swing | IO standard streams | SmartGWT | SmartGWT |
| **Server Technology** | N/A | N/A | NanoHTTPd web server | Jetty web server + H2 database |
| **Memory Requirement** | Normal | Very Low | Low | Low to Extreme |
| **Java requirement** | JRE 8 Full | JRE 8 lite |  JRE 8 lite |  JRE 8 lite |
| **User Security** | N/A | N/A | NO | YES<br>Encrypted login and communication |
| **FS protection** | NO | NO | NO | YES<br>including shared folder writeable (or not) depending on user rights |
| **Multi‑User** | NO | NO | NO | YES |
| **Multi‑Account** | YES | YES | NO | YES |
| **Multi‑Process** | YES | YES | YES | YES |
| **WebSocket** | N/A | N/A | YES | NO |
| **Long Polling Request** | N/A | N/A | YES | YES |
| **HTTP technology** | N/A | N/A | HTTP/1.1 | HTTP/1.1 +<br>HTTPS/2 with TLS 1.3 |