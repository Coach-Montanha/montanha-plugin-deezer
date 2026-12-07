# Montanha Deezer Plugin

> **Estágio inicial / esqueleto.** Este repositório ainda não tem código, manifesto de plugin, testes ou qualquer implementação. Este README descreve o **plano** — não uma implementação existente.

## O que este plugin deveria ser

O plugin oficial do Deezer para o **Montanha Music Lab**: permitir usar e importar a biblioteca do Deezer dentro do Spotube, da mesma forma que o [montanha-plugin-youtube](https://github.com/Coach-Montanha/montanha-plugin-youtube) faz para o YouTube Music — busca de metadados (faixas, álbuns, curtidas, recomendações) e integração com o host Spotube em runtime.

## Referência de formato (plano, não implementação)

Seguir o formato do plugin YouTube como referência:

- Plugin Kotlin Multiplatform, módulo único, compilado para JS e carregado pelo Spotube via Zipline.
- `plugin.json` declarando capacidades e a habilidade `METADATA`.
- `AGENTS.md` com comandos de build/teste, arquitetura e versões.
- `README` com setup, build, testes e instalação.
- Licença compatível com a do plugin YouTube (AGPL-3.0) — **a decidir antes de implementar**.

Nada disso existe ainda neste repositório.

## Próximos passos para implementar

1. Decidir a licença e o formato do plugin (confirmar compatibilidade com o Spotube e com o plugin YouTube).
2. Definir como autenticar e acessar a API do Deezer (conta do usuário, escopo e chaves — sem commitar segredos).
3. Criar o esqueleto Gradle/Kotlin espelhando a estrutura do plugin YouTube (`commonMain`, `jsMain`, `jvmTest`).
4. Implementar `MetadataUserAPI` e `MetadataTrackAPI` contra a API do Deezer.
5. Documentar build, testes e instalação neste README e criar o `AGENTS.md`.

## Decisão recomendada

Manter o repositório como esqueleto com este plano até alguém iniciar a implementação. Se após um ciclo de planejamento não houver implementação, **arquivar** o repositório em vez de mantê-lo como placeholder vazio — arquivamento é decisão do mantenedor (@Coach-Montanha), não foi feito neste PR.

## Licença

[MIT](LICENSE) — licença aplicada neste PR; confirmar com o mantenedor se AGPL-3.0 (mesma do plugin YouTube) seria mais adequada antes da implementação.
