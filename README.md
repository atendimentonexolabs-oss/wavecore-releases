# WaveCore v1.01 — NEXO LABS

> **Equalizador multi-dispositivo e motor de áudio desktop nativo para Windows 10/11 (64-bit).**  
> Processamento 100% local, ultraleve (~0,1% CPU / ~55 MB RAM), gratuito, offline e sem telemetria.

---

## Download Oficial

O download oficial do **WaveCore v1.01** é disponibilizado exclusivamente através do portal da **NEXO LABS** (com conta verificada):

- **Site Oficial:** [nexolabs-site.vercel.app/wavecore](https://nexolabs-site.vercel.app/wavecore)
- **Instalador:** `WaveCore_Setup.exe` (`59,86 MB`)
- **Plataforma:** Windows 10 / Windows 11 (64-bit)
- **Licença:** Gratuito e 100% offline
- **Data da Release:** 10/12/2026

---

## Destaques de Desempenho

| Métrica | Valor Médio | Detalhes |
| :--- | :--- | :--- |
| **Uso de CPU** | `~0,1%` | Medido em Windows 11 64-bit em uso contínuo |
| **Uso de RAM** | `~55 MB` | Engine desktop nativa (sem Electron / navegador embutido) |
| **Detecções de Segurança** | `0/70+` | Auditado em múltiplos motores independentes |
| **Operação** | `100% Offline` | Sem anúncios, sem assinatura e sem coleta de telemetria |

---

## Os 7 Módulos do WaveCore

### `MOD-01` — EQ 10 / 15 / 31 Bandas + Paramétrico + AutoEQ
- Equalização gráfica selecionável em 10, 15 ou 31 bandas com ajuste fino de ganho.
- Estágio paramétrico independente com controle de frequência, ganho e fator Q.
- Suporte à importação de perfis **AutoEQ** para calibração rápida de headsets, fones de referência e monitores de áudio.

### `MOD-02` — Aplicação Global ou Por Dispositivo
- Aplique um único perfil para todo o sistema operacional ou configure perfis isolados para cada fone, DAC, placa de som ou caixa de som.
- Detecção automática de troca e reconexão de dispositivos USB e Bluetooth.
- Perfis persistentes salvos localmente por endpoint de áudio.

### `MOD-03` — Sub-Bass, Bass Independentes, Super Bass (N/F/E) e Anti-Clipping
- Controle dedicado de **Sub-Bass (25 Hz – 55 Hz)** e **Bass (60 Hz – 110 Hz)** sem mascarar médios ou vocais.
- Três curvas de ganho **Super Bass** selecionáveis (**N**, **F** e **E**).
- Limitador dinâmico **Anti-Clipping** integrado para evitar distorções em volumes altos.

### `MOD-04` — Espectro FFT em Tempo Real
- Analisador espectral baseado em Transformada Rápida de Fourier (FFT) para leitura visual precisa de graves, médios e agudos.
- Renderização fluida de baixa sobrecarga sincronizada com a taxa de amostragem do dispositivo ativo.

### `MOD-05` — Som Duplicado Multi-Saída
- Espelhe o áudio do Windows simultaneamente para dois ou mais dispositivos físicos (ex.: headset + caixa de som ou placa de captura) sem depender de cabos virtuais de terceiros.
- Controle individual de nível por saída e recuperação automática caso um dispositivo secundário seja desconectado.

### `MOD-06` — Visual Personalizável
- Ajuste de transparência e contraste da interface principal.
- Suporte opcional a vídeo de fundo armazenado localmente.
- Perfis visuais independentes das configurações de áudio.

### `MOD-07` — Engine Ultraleve sem Telemetria
- Compilado nativamente para Windows 10/11 64-bit.
- Zero envio de métricas de áudio ou uso, zero processos desnecessários em segundo plano.

---

## Manual Rápido de Instalação e Uso

### 1. Instalação
1. Baixe o `WaveCore_Setup.exe` pelo site oficial da NEXO LABS.
2. *(Opcional, mas recomendado)* Valide a integridade do instalador usando os hashes SHA-256 / MD5 na seção abaixo.
3. Execute o `WaveCore_Setup.exe` e siga as etapas do instalador.
4. **Aviso do Windows SmartScreen:** por ser um instalador independente recente, o Windows SmartScreen pode exibir um alerta padrão na primeira execução. Caso apareça, clique em **Mais informações → Executar assim mesmo** após conferir os hashes oficiais.

### 2. Primeiros Passos
1. **Escolha o modo de aplicação (`MOD-02`):** no topo da interface, selecione se deseja aplicar o processamento em modo **Global** (todo o Windows) ou **Por Dispositivo** (isolado para o fone/caixa selecionado).
2. **Configure o Equalizador (`MOD-01`):** escolha entre 10, 15 ou 31 bandas, ative filtros paramétricos ou importe um arquivo de curva **AutoEQ** para o modelo do seu fone.
3. **Ajuste os Graves com Segurança (`MOD-03`):** regule **Sub-Bass (25–55 Hz)** e **Bass (60–110 Hz)** separadamente e mantenha o **Anti-Clipping** ativado para evitar estalos ou distorção.
4. **Som Duplicado (`MOD-05`):** caso queira ouvir em dois dispositivos ao mesmo tempo, ative o módulo **Multi-Saída**, selecione o dispositivo secundário e ajuste o volume independente de cada saída.
5. **Personalização (`MOD-06`):** ajuste a opacidade da janela ou defina um vídeo de fundo local nas configurações visuais.

---

## Auditoria de Segurança e Integridade (Checksums)

Todas as compilações do WaveCore passam por verificação independente e têm seus hashes publicados para conferência local.

### Relatórios de Auditoria (`WaveCore_Setup.exe`)
- **VirusTotal:** `0 detecções` — Limpo
- **Kaspersky Threat Intelligence:** `Arquivo seguro` — Verificado
- **Jotti Malware Scan:** `0/13 motores` — Limpo
- **Microsoft Security Intelligence:** `Aprovado` — Sem ameaças

### Hashes Oficiais (`v1.01`)
