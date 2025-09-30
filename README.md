# pest--monitor[README_RENDER.md](https://github.com/user-attachments/files/22628402/README_RENDER.md)
Deploy no Render (passo a passo)
1. Crie uma conta no https://render.com e faça login.
2. Clique em "New" → "Web Service" → escolha "Deploy Dockerfile" (ou use GitHub repo).
3. Se escolher Dockerfile, faça upload deste projeto (ou aponte para o repositório Git).
4. Configure a porta: Render passa a variável $PORT automaticamente — o Dockerfile e Gunicorn já usam isso.
5. Clique em 'Create Web Service' e aguarde o build. Ao final terá um domínio do tipo https://<seu-servico>.onrender.com
6. Acesse pelo navegador e use o app. Observações e uploads serão salvos no filesystem do container (volátil).

Nota: para persistência confiável, recomendo usar banco PostgreSQL ou montar um volume. Posso te ajudar a configurar isso se quiser.
