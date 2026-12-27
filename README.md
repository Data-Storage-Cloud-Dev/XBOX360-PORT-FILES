# XBOX360-PORT-FILES

> **Aviso:** Esse repositório é apenas um indexador de links, onde o link a seguir é utilizado apenas para orientar como conseguir extrair seus próprios arquivos do Xbox 360:
>
> 🔗 **Guia e Materiais de Orientação:** [Abrir pasta no Google Drive](https://drive.google.com/drive/folders/1xbBkfWwi4gFLoFiIJlCBTso4epjmSiFa?usp=sharing)

---

## Repositórios de Ports Nativos (Xbox 360 → Windows / Linux / Android)

Todos os ports abaixo utilizam recompilação estática via **ReXGlue SDK** e disponibilizam builds unificados por versão na aba **Releases** (Windows x64, Linux x64 / Steam Deck e Android ARM64):

| Jogo | Repositório | Downloads (Releases) |
| :--- | :--- | :--- |
| **Ben 10: Alien Force – Vilgax Attacks** | [Ben-10-AF-VA](https://github.com/Data-Storage-Cloud-Dev/Ben-10-AF-VA) | [Releases](https://github.com/Data-Storage-Cloud-Dev/Ben-10-AF-VA/releases) |
| **Ben 10 Ultimate Alien: Cosmic Destruction** | [Ben-10-Ultimate-Alien-Cosmic-Destruction-NATIVE-PC-PORT](https://github.com/Data-Storage-Cloud-Dev/Ben-10-Ultimate-Alien-Cosmic-Destruction-NATIVE-PC-PORT) | [Releases](https://github.com/Data-Storage-Cloud-Dev/Ben-10-Ultimate-Alien-Cosmic-Destruction-NATIVE-PC-PORT/releases) |
| **Ben 10: Omniverse** | [Ben-10-Omniverse-NATIVE-PC-PORT](https://github.com/Data-Storage-Cloud-Dev/Ben-10-Omniverse-NATIVE-PC-PORT) | [Releases](https://github.com/Data-Storage-Cloud-Dev/Ben-10-Omniverse-NATIVE-PC-PORT/releases) |

---

## Como usar os arquivos extraídos da sua cópia

Após extrair o conteúdo da sua própria cópia legal de Xbox 360 (garantindo que o arquivo `default.xex` e as pastas de assets estejam presentes), posicione os arquivos conforme a plataforma:

- **Windows (x64):**
  ```text
  <pasta_do_port>/extracted/default.xex
  ```
  Em seguida, execute o Launcher correspondente (`Ben10Launcher.exe`, `CosmicLauncher.exe` ou `OmniverseLauncher.exe`).

- **Linux (x64 / Steam Deck):**
  ```text
  <pasta_do_port>/extracted/default.xex
  ```
  Em seguida, execute `./launch.sh`.

- **Android (ARM64 Experimental):**
  Instale o `.apk` da aba **Releases**, abra o aplicativo uma vez para criar a estrutura de diretórios e copie os arquivos extraídos para:
  ```text
  /sdcard/Android/data/<package_id>/files/extracted/default.xex
  ```

---

## Disclaimer Legal

Este repositório **não hospeda nem distribui** arquivos protegidos por direitos autorais, imagens `.iso`, executáveis `.xex`, assets proprietários ou chaves de console. Ele atua exclusivamente como um indexador de links e documentação de apoio para usuários que possuem suas próprias cópias legais dos jogos de Xbox 360.
