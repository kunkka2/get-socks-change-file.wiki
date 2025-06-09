# Dependencies
- use
    - std::fs::File
    - std::time::Duration
    - std::sync::Arc
    - reqwest::Proxy
    - serde::{Serialize, Deserialize}
    - tokio
        - runtime
        - task
        - sync::{Mutex}
    - futures::future::join_all

# Test Dependencies


# Struct

- ProxySource 
    - socks_list_url: String
    - get_list_proxy: Option<String>

- Config 
    - proxy_sources: Vec<ProxySource>
    - cert_path: String

- Ipres 
    - usetime:Duration
    - ipstr:String

# Method main
- main
- async fn main_task
- async fn get_socks_list(oneproxy: ProxySource) -> String

```mermaid
---
title: main task
---
flowchart 
    id1[Read config.yaml]
    id2[loop config.proxy_sources]
    id3[get socks list]
    id4[filter out socks list]
    id1 --> id2 --> id3 --> id4
```