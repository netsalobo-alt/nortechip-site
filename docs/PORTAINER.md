# Publicar a página do NorteChip 5G

1. **DNS (Cloudflare):** registro A `chip` → `135.181.88.165`, proxy desligado (nuvem cinza), como o `descomplica`.
2. **Imagem:** cada push na `main` roda o workflow "Publicar imagem Docker" e publica `ghcr.io/netsalobo-alt/nortechip-site:latest`. O pacote no GHCR precisa estar **público** (Package settings → Change visibility), senão o servidor responde "unauthorized".
3. **Stack:** Portainer (https://portainer.nortetelecom.net.br) → Stacks → Add stack → nome `nortechip` → cole o `docker-compose.yml` → Deploy.
4. **Conferir:** https://chip.nortetelecom.net.br e https://chip.nortetelecom.net.br/saude (responde `ok`).

**Atualizar:** edite `index.html`/`style.css`/`img`, faça push na `main`, espere o workflow ficar verde e use "Update the stack" com "Re-pull image and redeploy".
