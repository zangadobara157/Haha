name: JZIN PC VIRTUAL - CONEXAO WINDOWS

on:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: jzin-tailscale
  cancel-in-progress: true

jobs:
  conectar:
    name: Verificar servidor Windows
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Validar configuracoes
        shell: bash
        env:
          TS_AUTH_KEY: ${{ secrets.TAILSCALE_AUTHKEY }}
          WINDOWS_IP: ${{ vars.WINDOWS_TAILSCALE_IP }}
        run: |
          set -Eeuo pipefail

          if [[ -z "${TS_AUTH_KEY:-}" ]]; then
            echo "::error::Secret TAILSCALE_AUTHKEY ausente."
            exit 1
          fi

          if [[ -z "${WINDOWS_IP:-}" ]]; then
            echo "::error::Variable WINDOWS_TAILSCALE_IP ausente."
            exit 1
          fi

          python3 - <<'PY'
          import os
          import ipaddress
          import sys

          value = os.environ["WINDOWS_IP"].strip()

          try:
              ip = ipaddress.ip_address(value)
          except ValueError:
              print("::error::O IP do Windows e invalido.")
              sys.exit(1)

          if ip.version != 4:
              print("::error::Informe um IPv4 do Tailscale.")
              sys.exit(1)

          if ip not in ipaddress.ip_network("100.64.0.0/10"):
              print("::error::O endereco nao pertence a faixa IPv4 do Tailscale.")
              sys.exit(1)

          print("Configuracoes validadas.")
          PY

      - name: Conectar ao Tailscale
        uses: tailscale/github-action@v4
        with:
          authkey: ${{ secrets.TAILSCALE_AUTHKEY }}
          ping: ${{ vars.WINDOWS_TAILSCALE_IP }}
          log-mode: normal

      - name: Verificar conectividade do servidor
        shell: bash
        env:
          WINDOWS_IP: ${{ vars.WINDOWS_TAILSCALE_IP }}
        run: |
          set -Eeuo pipefail

          python3 - <<'PY'
          import os
          import socket
          import sys

          host = os.environ["WINDOWS_IP"].strip()
          port = 3389

          print(f"Verificando servidor: {host}")
          print(f"Verificando porta TCP: {port}")

          try:
              connection = socket.create_connection(
                  (host, port),
                  timeout=15
              )
              connection.close()

              print("SUCESSO: servidor Windows respondeu na porta RDP.")

          except OSError as error:
              print("::error::Falha ao acessar o RDP do servidor Windows.")
              print(f"Detalhes: {error}")
              print("Confira o Tailscale, o RDP e o firewall do servidor.")
              sys.exit(1)
          PY

      - name: Resultado
        if: success()
        shell: bash
        run: |
          echo "JZIN PC VIRTUAL"
          echo "Tailscale conectado."
          echo "Teste de conectividade RDP concluido."
          echo "Servidor acessivel pela rede privada."
          echo "Verificacao finalizada com sucesso."

      - name: Registrar falha
        if: failure()
        shell: bash
        run: |
          echo "::error::A verificacao da infraestrutura falhou."
          echo "Consulte a etapa que apresentou erro."
