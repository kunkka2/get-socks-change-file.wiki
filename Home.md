Welcome to the get-socks-change-file wiki!

# First thing First
- [ ] test socks proxy work fun
> not native support
## Step A
```mermaid
stateDiagram
    state "tokio,future,yaml,reqwest" as adddep
    [*] --> Create
    Create--> adddep
    adddep --> main_code
    adddep --> test_code
    main_code --> github_action
    test_code --> github_action
    github_action--> [*]
```