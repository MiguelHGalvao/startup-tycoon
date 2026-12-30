# Higiene do repositório — revisão 2027

## Escopo
- A árvore de origem continha 1.300 arquivos em `.tmp/` (55.754.835 bytes), principalmente diretórios intermediários do pip, arquivos baixados, scripts temporários e configurações de teste.
- Retirar a árvore temporária da revisão atual e prevenir novas inclusões via .gitignore; sem reescrever o histórico. Não há referência de build ao diretório temporário nos arquivos fonte raiz revisados. O teste de gravação atômica usa arquivos com sufixo .tmp independentemente.
- Preservar a pasta `projeto-jogo-pygame-main/` por enquanto. Dos 45 arquivos, 25 têm conteúdo idêntico ao correspondente da raiz e 20 diferem; nenhum é exclusivo por caminho. Antes de remover, revisar as diferenças e decidir se a cópia deve ser preservada em tag/branch histórica. Não incluí-la no pacote Android.
- A raiz é a referência dos workflows existentes. Corrigimos a concatenação de duas implementações de `tools/build_web.py`, mantendo a versão determinística de empacotamento local e o template versionado; não há instalação de dependências durante esse build.
- Os workflows usam `dist/startup-tycoon-itch.zip` de forma consistente. A documentação reflete geração de artefato e não promete publicação.
- Não alterar licenças de terceiros nem licenciar o jogo em nome do autor sem confirmação. O projeto contém a licença DejaVu; a raiz não contém LICENSE do código do jogo na árvore examinada. Definir licença própria posteriormente.

## Homologação a concluir
- Conferir histórico e escopo das dependências acidentais; ausência de nomes comuns de segredo não prova ausência de credenciais.
- Validar build e jogo real em Windows, Linux, macOS, Android e navegador, incluindo persistência e internacionalização.
- Revisar dependências, sua versão e origem e permissões dos workflows antes de publicar.
- Apresentar uma versão demonstrável original e estável no portfólio. Não criar release, tag ou publicar sem aprovação.

A remoção da árvore atual não limpa o tamanho do histórico/clones antigos. Não realizar force push.

## CI Android — diagnóstico de 30/12/2026

A execução do PR #1 aprovou testes, Web e desktop (Windows, Linux e macOS); Android falhou antes da compilação porque Buildozer 1.6.0 normalizou `build-tools;38.0.0-rc2` para um identificador que o sdkmanager não reconheceu. A proposta fixa os pacotes Python de build observados, provisiona SDK estável isolado (API 34, Build Tools 34.0.0) no runner e evita atualização automática do SDK nessa execução. Mantém Android obrigatório e não muda a configuração padrão de atualização local. Nova compilação em CI pendente, incluindo eventuais erros posteriores do python-for-android/pygame; não declarar APK homologado até conclusão.
