# Oficina fé e Ciência

Slides da oficina **"Fazer ciência e anunciar o evangelho de forma criativa e acolhedora"**, apresentada por Rafael Ribeiro em 31/08/2024, em parceria com a Associação Brasileira de Cristãos na Ciência (ABC²).

**[Ver a apresentação em PDF](presentation/index.pdf)**

## Conteúdo

1. **Motivação**: por que estudar e comunicar as obras do Senhor
2. **Estudar**: a relação entre fé e ciência, e o que torna uma hipótese científica, com exemplos
3. **Anunciar**: como falar do evangelho com clareza, conhecendo o próximo e as ideias do nosso tempo

## Como compilar

É preciso ter uma distribuição LaTeX (MiKTeX ou TeX Live) com `latexmk`. Na raiz do repositório:

```
latexmk -cd -pdf presentation/index.tex
```

O resultado fica em `presentation/index.pdf`.

## Estrutura

- `presentation/index.tex`: arquivo principal
- `presentation/preamble/`: tema, pacotes e macros
- `presentation/slides/`: conteúdo, um arquivo por seção
