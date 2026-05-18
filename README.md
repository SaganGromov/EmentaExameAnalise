# EmentaExameAnalise

Repositório com a fonte em LaTeX e o PDF final da ementa do exame de qualificação em Análise, segunda área. O documento lista tópicos de Análise Funcional, Espaços de Hilbert, Teoria Espectral, Funções Harmônicas, Equações Elípticas e Espaços de Sobolev, além da bibliografia de referência.

## Arquivos

- `main.tex`: documento principal da ementa.
- `preamble.tex`: preâmbulo LaTeX com pacotes, comandos e configurações de estilo.
- `main.pdf`: versão compilada do documento.
- `unb.eps`: imagem usada no cabeçalho.
- `.gitignore`: regras para ignorar arquivos auxiliares gerados pelo LaTeX.

## Uso

Para editar o documento, altere `main.tex` e, se necessário, as configurações em `preamble.tex`. Em seguida, compile com uma distribuição LaTeX compatível.

Exemplo:

```bash
latexmk -pdf main.tex
