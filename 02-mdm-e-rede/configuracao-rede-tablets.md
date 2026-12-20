# POP: Configuração de Rede Wi-Fi e Políticas em Tablets via Mob Central (MDM)

- **Público-alvo:** Equipe de suporte técnico / estágio de TI
- **Tempo estimado:** 3 a 5 minutos por dispositivo
- **Nível de dificuldade:** Básico / Intermediário
- **Categoria:** MDM e Conectividade

---

## 🎯 Objetivo / Quando usar
Padronizar a reconexão de rede Wi-Fi e a **atualização de políticas e aplicativos** em tablets escolares gerenciados pelo **Mob Central (MDM)**, garantindo que os aparelhos estejam sempre sincronizados com a imagem/ISO oficial da rede estadual.

---

## 🌐 Arquitetura Básica de Redes (Segmentação)
Na infraestrutura escolar, cada categoria de equipamento opera em uma rede Wi-Fi (SSID) dedicada por questões de segurança, desempenho e controle de acesso:

| Tipo de Equipamento / Uso | Rede Recomendada | Tipo de Autenticação |
| :--- | :--- | :--- |
| **Tablets (uso discente)** | Rede dedicada de Tablets | Perfil salvo/gerenciado pelo MDM |
| **Notebooks / Chromebooks** | Rede dedicada de Notebooks | Perfil gerenciado ou rede institucional |
| **TVs e equipamentos de sala** | Rede dedicada de TVs | Credencial fixa (gerida pela unidade/TI) |
| **Secretaria e Gestão** | Rede Administrativa | Acesso restrito |
| **Alunos e Professores (BYOD / Geral)** | Rede `SEDUC` (Alunos / Professores) | Login individual (RA ou e-mail institucional) |

> **Nota de Segurança:** A equipe de estágio/suporte N1 normalmente **não possui a senha** das redes gerenciadas. Por isso, a reconexão deve ser feita sempre utilizando o perfil já existente em **Redes Salvas**, evitando expor credenciais ou conectar o tablet na rede errada.

---

## ✅ Pré-requisitos
- Tablet com bateria mínima recomendada de **20%** (ou conectado ao carregador).
- Aplicativo **Mob Central** instalado e ativo na tela inicial do dispositivo.

---

## 📋 Passo a Passo

### Parte 1: Reconectar à rede correta (via Redes Salvas)
1. **Verificar o status da conexão:** observe se o ícone de Wi-Fi na barra superior está ativo e com acesso à internet.
2. **Abrir as configurações de rede:** caso esteja desconectado, acesse as configurações de **Wi-Fi** do tablet (diretamente pelo painel rápido ou pelo atalho permitido no **Mob Central**).
3. **Utilizar uma rede já provisionada:**
   - Em vez de tentar inserir credenciais manualmente, vá até a opção **Redes salvas**.
   - Localize a rede dedicada dos **tablets** e toque em **Conectar**.
4. **Validar a conectividade:** aguarde o status mudar para **Conectado** (sem o aviso *"sem internet"*).

### Parte 2: Atualizar Políticas e Aplicativos (Mob Central)
1. **Abrir o Mob Central:** retorne à tela inicial e abra o aplicativo **Mob Central**.
2. **Forçar sincronização:** localize e toque na opção **"Atualizar políticas"**.
3. **Aguardar o provisionamento:** mantenha o tablet conectado à rede e à energia enquanto o MDM baixa ou atualiza automaticamente todos os aplicativos e configurações definidos na ISO oficial.
4. **Validar o resultado:** ao final do processo, verifique se os ícones dos aplicativos pedagógicos (como a Sala do Futuro) aparecem atualizados e abrem normalmente.

---

## 🛠️ Solução de Problemas Comuns

| Sintoma | Causa Provável | O que fazer |
| :--- | :--- | :--- |
| **Rede dos tablets não aparece em Redes Salvas** | Perfil removido acidentalmente ou tablet resetado fora do padrão. | Não conectar em rede administrativa. Escalar à gestão/suporte técnico N2 para reprovisionamento via MDM. |
| **"Conectado, sem internet"** | Falha temporária de DHCP/DNS ou instabilidade no ponto de acesso (AP) da sala. | Desativar e reativar o Wi-Fi ou aproximar o tablet de outro AP. Se vários aparelhos falharem ao mesmo tempo, reportar queda de link/AP. |
| **Apps não atualizam após clicar em "Atualizar políticas"** | Data/hora incorretas, bateria muito baixa ou oscilação na rede. | Conferir se **data e hora automáticas** estão ativadas, conectar ao carregador e executar **Atualizar políticas** novamente. |