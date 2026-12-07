# Decisões técnicas

- **Carimbo depois do conteúdo.** Carimbar no evento `pageAdded` do PDFKit escreve abaixo da margem inferior, o que cria páginas extras e empurra o conteúdo. O adapter escreve o conteúdo primeiro e depois percorre as páginas bufferizadas zerando a margem inferior só durante o carimbo.
- **Log antes da resposta.** O download só é entregue depois que o registro em `download_logs` é gravado; se o log falhar, o PDF não sai.
- **Erros de domínio em vez de exceções HTTP.** Casos de uso lançam `DocumentNotFoundError`, `InvalidCpfError` etc.; um `ExceptionFilter` traduz para status HTTP.
- **Unicidade à prova de corrida.** Além da checagem prévia, a violação `P2002` do banco é convertida em 409.
- **CPF validado dos dois lados com o mesmo código**, via `libs/shared`.
