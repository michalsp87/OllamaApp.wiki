<html>
<body>
<!--StartFragment--><html><head></head><body><p>Plan wdrożenia OllamaApp w Azure jako infrastructure as code. Bicep tworzy grupę zasobów z frontendem i dwoma kontenerami w Azure Container Apps. GitHub Actions loguje się do Azure przez OIDC (bez haseł), buduje obrazy do GHCR i wdraża infrastrukturę. Ollama z modelem jest dostępna tylko dla API i wyłącza się, gdy nikt nie pisze.</p>
<blockquote>
<p>Status: <strong>plan</strong>, nic nie jest jeszcze wdrożone.</p>
</blockquote>
<h2>Diagram</h2>
<pre><code class="language-mermaid">flowchart LR
    subgraph GH["GitHub"]
        repo["Repo OllamaApp&lt;br/&gt;kod + infra/*.bicep"]
        actions["GitHub Actions&lt;br/&gt;images → deploy → destroy"]
        ghcr[("GHCR&lt;br/&gt;obrazy api i ollama")]
        repo --&gt; actions
        actions --&gt;|build + push| ghcr
    end

    subgraph AZ["Azure – subskrypcja (pay-as-you-go)"]
        entra["Entra ID&lt;br/&gt;aplikacja + federated credential (OIDC)"]
        budget["Budżet 20 zł + alert e-mail"]
        subgraph RG["rg-ollamaapp-prod (tworzy Bicep)"]
            swa["Static Web Apps (Free)&lt;br/&gt;frontend React"]
            subgraph ENV["Container Apps Environment (Consumption)"]
                api["Container App: api&lt;br/&gt;publiczny HTTPS, logowanie Google&lt;br/&gt;0–1 replik"]
                ollama["Container App: ollama&lt;br/&gt;tylko wewnętrzny, 2 vCPU / 4 GiB&lt;br/&gt;qwen2.5:0.5b w obrazie, 0–1 replik"]
            end
        end
    end

    actions --&gt;|OIDC| entra
    actions --&gt;|deploy Bicep| RG
    ghcr --&gt;|pull obrazów| api
    ghcr --&gt;|pull obrazów| ollama
    swa --&gt;|API + token Google| api
    api --&gt;|http://ollama| ollama

    classDef manual fill:#fff3b0,stroke:#c9a400,color:#000
    classDef key fill:#cfe3ff,stroke:#2f6fd6,color:#000
    class entra,budget manual
    class ollama key
</code></pre>
<p>Żółte: do wyklikania ręcznie. Niebieskie: kontener z modelem.</p>
<h2>Kroki wdrożenia</h2>

# | Krok | Kto
-- | -- | --
1 | Przejście na pay-as-you-go + budżet 20 zł z alertem | ręcznie
2 | Entra ID: rejestracja aplikacji + federated credential dla repo michalsp87/OllamaApp, rola Contributor na subskrypcji | ręcznie
3 | Sekrety w GitHub: AZURE_CLIENT_ID, AZURE_TENANT_ID, AZURE_SUBSCRIPTION_ID | ręcznie
4 | infra/ollama/Dockerfile: obraz Ollamy z modelem w środku | kod
5 | infra/main.bicep na poziomie subskrypcji: grupa zasobów, Container Apps Environment, 2 kontenery, Static Web App | kod
6 | Workflow images: build + push obrazów do GHCR | kod
7 | Workflow deploy (what-if, potem create) i destroy (usuwa grupę zasobów) | kod
8 | Adres frontu w Google Cloud Console (Authorized JavaScript origins) i w CORS backendu | ręcznie


<h2>Koszty i ograniczenia</h2>
<ul>
<li>Darmowy limit Container Apps (plan Consumption): 180 000 vCPU-s i 360 000 GiB-s miesięcznie na subskrypcję, czyli ok. 25 h pracy Ollamy przy 2 vCPU i 4 GiB.</li>
<li>Po bezczynności pierwsza odpowiedź czeka na start kontenera: od kilkunastu sekund do ok. minuty.</li>
<li>Model 3b na CPU będzie wolny. Na start lepszy 0.5b albo 1.5b.</li>
<li>GHCR zamiast płatnego Azure Container Registry.</li>
<li>Konto testowe może mieć niskie limity vCPU w regionie.</li>
<li>Konto free Azure: kredyt 200 USD na 30 dni, potem trzeba przejść na pay-as-you-go, inaczej usługi zostaną wyłączone.</li>
</ul>
<h2>Otwarte pytania</h2>
<ul>
<li><strong>Region Azure?</strong> Propozycja: West Europe.</li>
<li><strong>Model na start?</strong> Propozycja: <code>qwen2.5:0.5b</code>.</li>
<li><strong>Grupa zasobów na stałe czy usuwana po testach?</strong> Propozycja: usuwana workflowem <code>destroy</code>, gdy aplikacja nie jest używana.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>