|                | Standalone mode | CLI mode | Server mode | Full Server mode |
|----------------|:---------------:|:---------:|:-----------:|:----------------:|
| **Common Usage** | Graphical Desktop OS | Batch scripts | Personal server & NAS | Internet server |
| **Technology** | Swing | IO standard streams | NanoHTTPd web server | Jetty web server + H2 database |
| **Security** | N/A | N/A | NONE | YES : User encrypted DB, HTTPS with TLS 1.3 and H2 |
| **Multi-User** | NO | NO | NO | YES |
| **Multi-Account** | YES | YES | NO | YES |
| **Multi-Process** | YES | YES (but&nbsp;not&nbsp;recommended) | YES | YES |