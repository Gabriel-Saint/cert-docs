# Certificados

Fluxo: o aluno **solicita** o certificado de um curso → o ADMIN **aprova** (emite) ou recusa com motivo → o aluno **baixa** o PDF → qualquer pessoa **verifica** pelo código ou QR Code, sem login.

- **Modelo estilo diploma**, frente e verso: nome do aluno, assinaturas, registro nº/livro/folha e conteúdo programático.
- **PDF 100% vetorial**: template HTML/CSS impresso por um Chromium sem interface (Playwright). Todos os ornamentos e o QR Code são SVG e as fontes vão embutidas no arquivo — sem imagens, texto selecionável e nítido em qualquer zoom.
- **Código de verificação** aleatório de 60 bits (`CERT-7K3F-9QX2-M8PD`), **registro sequencial por ano** e **dois hashes**: o dos dados (impresso no verso) e o do arquivo (guardado para detectar PDF editado).
- **Snapshot**: os dados são congelados na emissão; mudar o nome do aluno ou do curso depois não altera o certificado.
- **Revogação** com motivo: o certificado continua no histórico e a verificação pública passa a mostrar "revogado".

| Método                | Rota                                            | Acesso      | Descrição                             |
| --------------------- | ----------------------------------------------- | ----------- | ------------------------------------- |
| GET                   | `/courses`                                      | USER, ADMIN | Cursos ativos com módulos             |
| POST · PATCH · DELETE | `/courses`                                      | ADMIN       | Cadastro de cursos                    |
| POST                  | `/certificate-requests`                         | USER, ADMIN | Solicita certificado                  |
| GET                   | `/me/certificate-requests` · `/me/certificates` | USER, ADMIN | Meus pedidos e certificados           |
| GET                   | `/certificate-requests?status=`                 | ADMIN       | Fila de pedidos                       |
| POST                  | `/certificate-requests/:id/approve` · `/reject` | ADMIN       | Aprova (emite) ou recusa              |
| GET                   | `/certificates` · `/certificates/:id`           | ADMIN       | Histórico com filtros e detalhe       |
| GET                   | `/certificates/:id/pdf`                         | dono, ADMIN | Baixa o PDF                           |
| POST                  | `/certificates/:id/revoke`                      | ADMIN       | Revoga com motivo                     |
| GET                   | `/public/certificates/:code`                    | público     | Verificação (30 req/min por IP)       |
| POST                  | `/public/certificates/:code/file-check`         | público     | Confere se o PDF enviado é o original |

Para gerar certificados rodando a API fora do Docker, baixe o Chromium uma vez: `npx playwright install --only-shell chromium`.
