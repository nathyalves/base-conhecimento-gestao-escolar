# POP: Coleta de Número de Série via PowerShell (Inventário Rápido)

- **Público-alvo:** Equipe de suporte técnico / estágio de TI
- **Tempo estimado:** 1 minuto por máquina
- **Nível de dificuldade:** Intermediário
- **Categoria:** Troubleshooting, Hardware e Sistema Operacional

---

## 🎯 Objetivo / Quando usar
Obter o **Número de Série (Serial Number)** diretamente pela BIOS/sistema operacional via **PowerShell** quando a etiqueta física na carcaça do notebook estiver **apagada, rasgada ou removida**. Essencial para manter o inventário (ITAM) íntegro e abrir chamados de garantia.

## ✅ Pré-requisitos
- Notebook com sistema operacional Windows ligando normalmente.
- Acesso ao terminal (**PowerShell** ou **Prompt de Comando / CMD**).

---

## 📋 Passo a Passo

1. **Abrir o PowerShell:** pressione **`Win` + `X`** e selecione **Terminal** ou **Windows PowerShell** (ou pesquise por *PowerShell* no menu Iniciar).
2. **Executar o comando de consulta:** copie e cole o comando abaixo e pressione **Enter**:

   ```powershell
   Get-CimInstance -ClassName Win32_BIOS | Select-Object SerialNumber
   ```
3. **Alternativa compatível com versões mais antigas (CMD/PowerShell):**

   ```cmd
   wmic bios get serialnumber
   ```


## 🛠️ Solução de Problemas Comuns

- **Resultado em branco ou "To be filled by O.E.M.":** alguns fabricantes/lotes não gravam o serial na tabela SMBIOS. Nesse caso, tente verificar dentro da BIOS/UEFI ou na etiqueta interna sob a bateria/tampa (quando removível e autorizado).

- **Erro de comando não reconhecido (wmic):** em versões recentes do Windows 11, o wmic foi descontinuado por padrão. Utilize sempre o comando principal via Get-CimInstance no PowerShell.
