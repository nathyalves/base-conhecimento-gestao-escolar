# POP: Checkup de Saúde e Diagnóstico Preventivo (Windows 11)

- **Público-alvo:** Equipe de suporte técnico / estágio de TI
- **Tempo estimado:** 10 a 15 minutos por máquina
- **Nível de dificuldade:** Intermediário
- **Categoria:** Troubleshooting, Hardware e Sistema Operacional

---

## 🎯 Objetivo / Quando usar
Padronizar a **rotina de checkup preventivo** em notebooks escolares com **Windows 11**, permitindo identificar gargalos de desempenho, desgaste de bateria, espaço em disco crítico ou arquivos corrompidos *antes* que o equipamento pare de funcionar em sala de aula.

## ✅ Pré-requisitos
- Notebook ligado e conectado ao carregador (para testes de sistema e atualizações).
- Conta com privilégios de administrador (necessário para comandos de reparo via terminal).
- Conexão estável com a internet (apenas para checagem de atualizações).

---

## 📋 Checklist Rápida de Diagnóstico

### 1. Inspeção Física Básica
- [ ] Tela sem trincas, manchas ou falhas de toque/imagem;
- [ ] Dobradiças firmes (sem folga excessiva ou carcaça abrindo ao fechar);
- [ ] Teclado e touchpad respondendo normalmente (testar teclas principais e acentuação em `ABNT2`);
- [ ] Portas USB, HDMI e conector de carga firmes e sem sujeira/mau contato.

### 2. Desempenho e Processos (Gerenciador de Tarefas)
1. Pressione **`Ctrl` + `Shift` + `Esc`** para abrir o **Gerenciador de Tarefas**.
2. Na aba **Desempenho**, verifique em repouso (sem programas abertos):
   - **CPU:** uso ideal abaixo de **15–20%**;
   - **Memória (RAM):** ideal abaixo de **70%** sem aplicativos abertos;
   - **Disco (SSD/HD):** se estiver travado em **100%**, pode indicar atualização em segundo plano, serviço travado ou falha de disco.
3. Na aba **Aplicativos de inicialização**, desative programas desnecessários que pesam ao ligar a máquina (ex.: inicializadores de mensageiros ou utilitários não essenciais).

### 3. Armazenamento e Limpeza Rápida
1. Pressione **`Win` + `I`** > **Sistema** > **Armazenamento**.
2. Confirme se há pelo menos **15% a 20% de espaço livre** na unidade principal (`C:`).
3. Ative ou execute a **Limpeza de Arquivos Temporários** (em *Arquivos temporários*) para remover cache de atualizações antigas e lixo do sistema.

### 4. Saúde da Bateria (Relatório Nativo)
1. Pressione **`Win` + `X`** e selecione **Terminal (Admin)** ou **PowerShell**.
2. Execute o comando abaixo para gerar o relatório de bateria:

   ```powershell
   powercfg /batteryreport
   ```

3. Abra o arquivo HTML gerado no caminho exibido pelo terminal (geralmente em `C:\Windows\System32\battery-report.html`).
4. Compare os valores **Design Capacity** (capacidade original de fábrica) e **Full Charge Capacity** (capacidade atual):
   - Se a capacidade atual estiver **abaixo de 60%** da original, a bateria já apresenta desgaste severo e deve ser sinalizada no inventário.

### 5. Integridade do Sistema (Reparo Nativo)
Se o notebook apresentar lentidão anormal, travamentos ou erros de tela, execute no **Terminal (Admin)**:

```powershell
sfc /scannow
```

- Aguarde a verificação até **100%**. O próprio Windows corrigirá automaticamente arquivos protegidos do sistema que estejam corrompidos.
- *Opcional (em casos persistentes):* execute `DISM /Online /Cleanup-Image /RestoreHealth` antes de rodar o `sfc /scannow` novamente.

### 6. Atualizações e Segurança
1. Acesse **Configurações (`Win` + `I`)** > **Windows Update** e verifique se há atualizações críticas ou de segurança pendentes.
2. Em **Privacidade e segurança** > **Segurança do Windows**, confirme se o **Microsoft Defender** está ativo e sem alertas pendentes.

---

## 🛠️ Critério de Encaminhamento (Após o Checkup)

| Resultado do Checkup | Ação Recomendada | Status no Inventário |
| :--- | :--- | :--- |
| **Todos os itens OK** | Liberar para uso no carrinho/sala. | `Em uso` / `Bom` |
| **Lentidão leve ou bateria desgastada (mas utilizável)** | Otimizar inicialização, limpar temporários e registrar observação. | `Em uso` / `Regular` |
| **Erro persistente de sistema** | Realizar formatação/reimagem via ISO oficial (ver POP `formatacao-iso-customizada.md`). | `Em Manutenção` |
| **Dano físico grave (tela, dobradiça, não carrega)** | Abrir chamado em `Controle_Manutencao` e separar do lote. | `Em Manutenção` ou `Inservível` |