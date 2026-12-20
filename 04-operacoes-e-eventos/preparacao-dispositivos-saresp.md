# POP: Levantamento e Preparação de Dispositivos para o SARESP (Prova Digital Vunesp)

- **Público-alvo:** Equipe de gestão, secretaria e suporte técnico / estágio de TI
- **Tempo estimado:** 15 a 30 minutos por carrinho/lote (conforme a quantidade de aparelhos)
- **Nível de dificuldade:** Intermediário
- **Categoria:** Operações e Avaliações Externas

---

## 🎯 Objetivo / Quando usar
Padronizar o **levantamento cadastral no portal Prova Digital Vunesp**, a conferência técnica e a preparação em lote dos dispositivos escolares (notebooks, Chromebooks e tablets) antes da aplicação do **SARESP**, garantindo que o parque informado corresponda exatamente aos aparelhos aptos para a prova.

> **Nota de Privacidade:** Em repositórios públicos, utilize apenas exemplos fictícios ou anonimizados. **Nunca** publique o CIE real da escola (se quiser manter anonimato total), credenciais de acesso ao portal Vunesp ou dados de alunos.

## ✅ Pré-requisitos
- Lista atualizada de equipamentos operacionais no inventário (`Inventario_Geral`).
- Acesso ao portal **Prova Digital Vunesp** (com o perfil autorizado da gestão/unidade).
- **Código CIE** (Centro de Informações Educacionais) da unidade escolar.
- Carregadores e carrinhos de recarga funcionando.
- Acesso estável à rede Wi-Fi homologada para cada categoria de aparelho.

---

## 📋 Passo a Passo

### Parte 1: Triagem e Separação Física
1. **Conferir o inventário:** separe apenas os equipamentos com status **`Em uso`** e condição **`Bom`** (ou `Regular` sem falhas em tela, teclado, mouse/touchpad ou bateria).
2. **Isolar equipamentos críticos:** retire previamente do lote aparelhos com tela trincada, teclado falhando, lentidão severa ou defeito de carregamento, deixando-os sinalizados para manutenção.
3. **Separar reserva técnica:** reserve, sempre que possível, de **10% a 15%** de aparelhos extras já carregados para substituição imediata no dia da prova.

### Parte 2: Levantamento de Aparelhos no Portal Prova Digital Vunesp
1. **Acessar o portal:** entre no site oficial da **Prova Digital Vunesp** utilizando as credenciais administrativas da unidade escolar.
2. **Iniciar o levantamento da unidade:** localize a seção de levantamento/cadastro de dispositivos e informe o **CIE da escola** para vincular o parque à unidade correta.
3. **Registrar os dados de cada aparelho:** preencha os campos solicitados pelo portal utilizando como base a sua planilha de inventário (`Inventario_Geral`):
   - **Código / Identificador:** `ID_Ativo` (ex.: `CH001`, `PP001`, `TB005`) ou número de série (quando solicitado; caso a etiqueta esteja ilegível, consulte via PowerShell conforme o POP `coletar-numero-serie-powershell.md`);
   - **Nome do aparelho:** identificação lógica ou patrimônio interno da unidade;
   - **Tipo de aparelho:** categoria correspondente (**Chromebook**, **Notebook** ou **Tablet**);
   - **Demais atributos técnicos solicitados:** fabricante/modelo, sistema operacional e status de disponibilidade, conforme o formulário vigente.
4. **Revisar e salvar:** confira se a quantidade total informada no portal bate com a contagem física dos carrinhos aptos antes de finalizar o envio.

### Parte 3: Validação Técnica e Checklist Final (Véspera e Dia da Prova)
- [ ] Todos os dispositivos carregados em **100%** (e mantidos nos carrinhos até o início da aplicação);
- [ ] Conectividade validada na rede Wi-Fi correta para cada categoria (notebooks ou tablets);
- [ ] Data e hora sincronizadas automaticamente;
- [ ] Layout do teclado conferido em **Português (Brasil - ABNT2)**;
- [ ] Tela na orientação normal (**Paisagem**);
- [ ] Navegador/aplicativo da avaliação aberto e atualizado (em tablets, executar **"Atualizar políticas"** no Mob Central previamente);
- [ ] Reserva técnica testada e posicionada em local de fácil acesso.

---

## 🛠️ Solução de Problemas Comuns

| Sintoma | Causa Provável | O que fazer |
| :--- | :--- | :--- |
| **Divergência entre o total no site e o físico** | Aparelho danificado/inservível cadastrado por engano ou equipamento recém-reparado não incluído. | Cruzar o relatório do portal com a aba `Inventario_Geral` (filtrando apenas `Em uso`) e atualizar o levantamento. |
| **Aparelho sem etiqueta para preencher o código** | Etiqueta física apagada ou removida. | Consultar o serial pela BIOS ou PowerShell (`Get-CimInstance -ClassName Win32_BIOS`) antes de cadastrar. |
| **Queda de Wi-Fi em vários aparelhos ao mesmo tempo** | Sobrecarga no ponto de acesso (AP) da sala ou instabilidade no link local. | Evitar concentrar todos os carrinhos em um único roteador; acionar a gestão/suporte caso a queda persista. |
| **Aparelho trava durante a prova** | Falha pontual de sistema ou memória cheia. | Substituir imediatamente pelo equipamento da **reserva técnica** e registrar o incidente após o término. |