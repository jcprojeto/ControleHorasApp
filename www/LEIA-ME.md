# Controle de Horas — Máquinas e Operadores (App Android)

## Como gerar o APK (sem instalar nada no computador)
1. Crie um repositório novo no github.com.
2. Envie todo o conteúdo desta pasta (botão "Add file > Upload files", arraste tudo, inclusive a pasta `.github`).
3. Abra a aba **Actions**. O processo "Gerar APK" roda sozinho (~5 min).
4. Ao terminar, clique na execução e baixe **ControleHoras-apk** (zip com o `app-debug.apk`).
5. Copie o APK para o celular e instale (permita "instalar apps de fontes desconhecidas").

## Alternativa: Android Studio
`npm install` → `npx cap add android` → `npx cap sync android` → abra a pasta `android` no Android Studio → Build > Build APK.

## Funções
- Cadastro de máquinas: código, placa/série, modelo e medição por **Horas**, **KM** ou **Horas e KM** (com valor por hora e/ou por km).
- Cadastro de operadores com a máquina que opera (já vem selecionada no apontamento).
- ⚡ Apontamento rápido por foto: tira a foto do horímetro/odômetro, o app lê o valor, pega a última leitura da máquina e calcula as horas (ou km) trabalhadas; mostra o total acumulado do operador no mês.
- Início e fim do trabalho com hora, horímetro e/ou KM e foto do painel (data/hora gravadas na foto).
- Leitura automática do horímetro ou do odômetro pela foto, sem internet (confira sempre o valor lido).
- Relatório diário: horas trabalhadas, km rodados e horas de relógio, totais por operador e por máquina, valor estimado.
- Ao encerrar cada trabalho: relatório individual (operador, data, máquina, horas trabalhadas / km rodados) para enviar em PDF ou texto.
- Extrato por período (hoje, 7 dias, este mês, mês passado ou datas à escolha), de todos ou filtrando operador/máquina: dia a dia com subtotal e acumulado, totais por operador e por máquina. Envio em PDF, texto (WhatsApp) e planilha.
- Dados ficam salvos no celular (funciona offline). Use "Backup" para salvar tudo num arquivo.
