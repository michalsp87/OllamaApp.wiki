Plan wdrożenia OllamaApp w Azure jako infrastructure as code. Bicep tworzy grupę zasobów z frontendem i dwoma kontenerami w Azure Container Apps. GitHub Actions loguje się do Azure przez OIDC (bez haseł), buduje obrazy do GHCR i wdraża infrastrukturę. Ollama z modelem jest dostępna tylko dla API i wyłącza się, gdy nikt nie pisze.
 
> Status: **plan**, nic nie jest jeszcze wdrożone.
 
## Diagram
 
```mermaid
flowchart LR
    subgraph GH["GitHub"]
        repo["Repo OllamaApp<br/>kod + infra/*.bicep"]
        actions["GitHub Actions<br/>images → deploy → destroy"]
        ghcr[("GHCR<br/>obrazy api i ollama")]
        repo --> actions
        actions -->|build + push| ghcr
    end
 
    subgraph AZ["Azure – subskrypcja (pay-as-you-go)"]
        entra["Entra ID<br/>aplikacja + federated credential (OIDC)"]
        budget["Budżet 20 zł + alert e-mail"]
        subgraph RG["rg-ollamaapp-prod (tworzy Bicep)"]
            swa["Static Web Apps (Free)<br/>frontend React"]
            subgraph ENV["Container Apps Environment (Consumption)"]
                api["Container App: api<br/>publiczny HTTPS, logowanie Google<br/>0–1 replik"]
                ollama["Container App: ollama<br/>tylko wewnętrzny, 2 vCPU / 4 GiB<br/>qwen2.5:0.5b w obrazie, 0–1 replik"]
            end
        end
    end
 
    actions -->|OIDC| entra
    actions -->|deploy Bicep| RG
    ghcr -->|pull obrazów| api
    ghcr -->|pull obrazów| ollama
    swa -->|API + token Google| api
    api -->|http://ollama| ollama
 
    classDef manual fill:#fff3b0,stroke:#c9a400,color:#000
    classDef key fill:#cfe3ff,stroke:#2f6fd6,color:#000
    class entra,budget manual
    class ollama key
```
 
Żółte: do wyklikania ręcznie. Niebieskie: kontener z modelem.
 
## Kroki wdrożenia
 
| # | Krok | Kto |
|---|---|---|
| 1 | Przejście na pay-as-you-go + budżet 20 zł z alertem | ręcznie |
| 2 | Entra ID: rejestracja aplikacji + federated credential dla repo `michalsp87/OllamaApp`, rola Contributor na subskrypcji | ręcznie |
| 3 | Sekrety w GitHub: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` | ręcznie |
| 4 | `infra/ollama/Dockerfile`: obraz Ollamy z modelem w środku | kod |
| 5 | `infra/main.bicep` na poziomie subskrypcji: grupa zasobów, Container Apps Environment, 2 kontenery, Static Web App | kod |
| 6 | Workflow `images`: build + push obrazów do GHCR | kod |
| 7 | Workflow `deploy` (`what-if`, potem `create`) i `destroy` (usuwa grupę zasobów) | kod |
| 8 | Adres frontu w Google Cloud Console (Authorized JavaScript origins) i w CORS backendu | ręcznie |
 
## Koszty i ograniczenia
 
- Darmowy limit Container Apps (plan Consumption): 180 000 vCPU-s i 360 000 GiB-s miesięcznie na subskrypcję, czyli ok. 25 h pracy Ollamy przy 2 vCPU i 4 GiB.
- Po bezczynności pierwsza odpowiedź czeka na start kontenera: od kilkunastu sekund do ok. minuty.
- Model 3b na CPU będzie wolny. Na start lepszy 0.5b albo 1.5b.
- GHCR zamiast płatnego Azure Container Registry.
- Konto testowe może mieć niskie limity vCPU w regionie.
- Konto free Azure: kredyt 200 USD na 30 dni, potem trzeba przejść na pay-as-you-go, inaczej usługi zostaną wyłączone.
 
## Otwarte pytania
 
- **Region Azure?** Propozycja: West Europe.
- **Model na start?** Propozycja: `qwen2.5:0.5b`.
- **Grupa zasobów na stałe czy usuwana po testach?** Propozycja: usuwana workflowem `destroy`, gdy aplikacja nie jest używana.