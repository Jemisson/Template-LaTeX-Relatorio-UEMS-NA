<p align="center">
  <img src="images/logo_uems.png" alt="Logo da UEMS" width="220">
</p>

# Modelo de Relatório Final de Estágio - UEMS

Este projeto é um modelo em LaTeX para a elaboração do Relatório Final de Estágio do curso de Sistemas de Informação da Universidade Estadual de Mato Grosso do Sul (UEMS), Unidade de Nova Andradina.

O arquivo principal é o `main.tex`. Ele contém a estrutura completa do relatório, incluindo capa, seções textuais, exemplos de figuras, exemplos de tabelas, referências bibliográficas e página de assinaturas.

## O que este modelo contém

O relatório está organizado com seções próprias para descrever a experiência de estágio:

- Descrição da Empresa;
- Objetivo do Estágio;
- Atividades e Tecnologias;
- Atividades Desenvolvidas;
- Ferramentas e Tecnologias;
- Figuras, Telas e Evidências Visuais;
- Processo;
- Principais Contribuições;
- Aprendizado;
- Impacto;
- Desafios e Soluções;
- Habilidades Desenvolvidas;
- Próximos Passos;
- Referências;
- Assinaturas.

Ao longo dos capítulos, o modelo contém caixas de orientação com diretrizes de escrita. Essas caixas explicam o que deve ser escrito em cada parte do relatório, sugerem formas de organização do texto e apresentam exemplos de informações que podem ser incluídas.

Após ler e utilizar as orientações, remova as caixas `orientacao` e substitua os textos de exemplo pelo conteúdo real do seu relatório.

## Como utilizar

1. Abra o arquivo `main.tex`.
2. Preencha os dados da capa, como nome do estagiário, unidade, curso, matrícula, semestre, empresa, supervisor e professor orientador.
3. Substitua os trechos como `Escreva aqui o conteúdo desta seção` pelo texto do seu relatório.
4. Leia as caixas de orientação presentes em cada seção para entender o que deve ser abordado.
5. Apague as caixas de orientação após concluir a escrita.
6. Atualize as figuras, tabelas, legendas e referências conforme a necessidade do seu relatório.
7. Compile o projeto para gerar o PDF final.

## Imagens

As imagens utilizadas pelo relatório ficam na pasta `images`.

O modelo já inclui:

- `images/logo_uems.png`: logo da UEMS usada na capa e neste README;
- `images/exemplo1.png`: imagem de exemplo usada nas seções de figuras.

Para adicionar uma nova imagem, coloque o arquivo dentro da pasta `images` e utilize no LaTeX:

```latex
\begin{figure}[H]
  \centering
  \includegraphics[width=0.9\textwidth]{images/nome-da-imagem.png}
  \caption{Descrição da imagem.}
  \label{fig:nome-da-imagem}
\end{figure}
```

## Referências bibliográficas

As referências devem ser cadastradas no arquivo `references.bib`.

O modelo utiliza `biblatex` com o backend `biber`. Para citar uma referência no texto, use a chave cadastrada no arquivo `.bib`.

Exemplos disponíveis no modelo:

```latex
\citelower{rfc6749}
\citeauthorandyear{rfc6749}
```

## Como compilar

Se estiver usando uma distribuição LaTeX com `latexmk`, compile com:

```bash
latexmk -pdf main.tex
```


O arquivo final será gerado como:

```text
main.pdf
```

## Estrutura do projeto

```text
.
├── images/
│   ├── exemplo1.png
│   └── logo_uems.png
├── main.tex
├── references.bib
└── readme.md
```

<p align="center">
  Feito com ❤️ por Prof. Me. Jemison Santos para uso nas disciplinas de estágio obrigatório
</p>
