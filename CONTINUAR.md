# Projeto: Ikemen GO no iPhone

## Objetivo
- IPA do Ikemen GO que rode o mesmo conteúdo, sem fechar sozinho.
- Pasta acessível pelo app Arquivos para chars e stages.

## Estado
- `.github/workflows/build-ios.yml` agora está no caminho reconhecido pelo GitHub Actions; compila o código oficial, aplica GCPercent=50 no build iOS e ativa o compartilhamento de arquivos no Info.plist. AINDA NÃO FOI TESTADO.
- Base: https://github.com/ikemen-engine/Ikemen-GO (ver BUILDING.md, seção iOS)
- App iOS (wrapper): https://github.com/Jesuszilla/ikemen-ios

## Próximos passos
1. Rodar o workflow e corrigir os erros do log.
2. Instalar o IPA e conferir onde o app guarda `chars/` e `stages/`.
   Se não for em Documents, ajustar o wrapper.
3. Reproduzir o fechamento e pegar o log em Ajustes > Privacidade e Segurança >
   Análise e Melhorias > Dados de Análise (procurar JetsamEvent).
4. Só depois otimizar memória, medindo antes e depois.

## Ajuste já aplicado (não testado)
- O workflow cria `src/memoria_ios.go` com `debug.SetGCPercent(50)`: o coletor de lixo do Go
  roda mais vezes, com menos pico de memória e mais uso de CPU.
  Não afeta texturas nem memória alocada em C. Se houver travadinhas, testar 75 ou remover.
