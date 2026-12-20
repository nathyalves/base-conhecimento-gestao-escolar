# POP: Formatação e Reimagem via Pendrive Bootável (ISO Customizada)

- **Público-alvo:** Equipe de suporte técnico / estágio de TI
- **Tempo estimado:** 30 a 45 minutos por máquina
- **Nível de dificuldade:** Intermediário
- **Categoria:** Troubleshooting, Hardware e Sistema Operacional

---

## 🎯 Objetivo / Quando usar
Reinstalar o sistema operacional utilizando a **imagem (ISO) oficial homologada pelo governo** quando um notebook apresentar corrupção de sistema, lentidão severa irreversível ou erro de inicialização.

> **Atenção:** A formatação apaga **todos os arquivos locais** da máquina. Em dispositivos de uso administrativo ou docente, confirme antes se há backup dos arquivos necessários.

## ✅ Pré-requisitos
- **Pendrive bootável** previamente preparado com a ISO oficial da rede estadual.
- Notebook conectado ao **carregador** (nunca iniciar a formatação apenas na bateria).
- Chave ou acesso à rede institucional após o término para validação.

---

## 📋 Passo a Passo

1. **Conectar a mídia de boot:** com o notebook desligado, conecte o carregador e insira o pendrive bootável em uma porta USB.
2. **Acessar o Menu de Boot (ou BIOS/UEFI):** ligue o notebook e pressione repetidamente a tecla de atalho do fabricante (mais comuns: **`F12`**, **`F10`**, **`F2`**, **`Del`** ou **`Esc`**).
3. **Selecionar o pendrive:** no menu de boot, escolha o dispositivo USB correspondente à mídia de instalação e pressione **Enter**.
4. **Executar a reinstalação:**
   - Aguarde o carregamento do instalador da ISO customizada.
   - Siga as instruções na tela (quando a ISO for automatizada, apenas confirme o início da restauração; em instalações manuais, selecione a partição principal e prossiga com a formatação limpa).
5. **Remover o pendrive no momento correto:** após a cópia dos arquivos e primeira reinicialização, remova o pendrive para evitar que o instalador reinicie do zero.
6. **Validação pós-formatação (Checklist):**
   - [ ] Sistema inicializa normalmente sem erros;
   - [ ] Teclado, touchpad, áudio e Wi-Fi funcionando;
   - [ ] Data e hora sincronizadas;
   - [ ] Aplicativos e configurações padrão da imagem presentes;
   - [ ] Atualização do status na planilha `Inventario_Geral` / `Controle_Manutencao`.

---

## 🛠️ Solução de Problemas Comuns

- **Pendrive não aparece no Menu de Boot:** testar outra porta USB (preferencialmente USB 2.0/preta), verificar se o **Secure Boot** ou o modo **UEFI/Legacy** na BIOS é compatível com a mídia gravada.
- **Instalação trava ou dá erro de leitura:** o pendrive pode estar corrompido ou a porta USB com mau contato; testar com outra mídia homologada.