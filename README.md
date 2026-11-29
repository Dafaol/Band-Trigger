# 🚀 Band Trigger (v1.9.1)

🌎 *Choose your language / Escolha seu idioma*

[![English](https://img.shields.io/badge/English-blue?style=for-the-badge)](#english)
[![Português](https://img.shields.io/badge/Portugu%C3%AAs-green?style=for-the-badge)](#portugues)

---

<a id="english"></a>

## 🇺🇸 English

### 💡 *“Smartbands were designed to track steps and skip songs. I decided they could do more.”*

Band Trigger turns your smartband’s media buttons into controls for your Android phone. Use your wrist to switch on a light, wake your PC, start a GPS trip or check how much fuel is left in your motorcycle. The phone runs the action and updates the information shown on the band’s media screen.

---

### ✨ Automations

- **Smart home webhooks.** Send HTTP requests to a local device, Home Assistant, IFTTT or another service that accepts webhooks.
- **Wake on LAN.** Wake a compatible PC from your wrist using its network adapter’s MAC address.
- **Google Calendar sync.** Turn calendar events scheduled for the next 24 hours into smartband alarms in a dedicated folder. Create entries as calendar **events** with a start time. Google Tasks and Reminders are outside the sync scope.
- **Smartband alarms.** Create offline alarms, choose repeat days and receive vibration alerts until the alarm is dismissed.
- **Persistent counter.** Count from your wrist and follow the total in a phone notification with a quick reset button.
- **Folders and custom order.** Organize automations into folders and drag items into the order you want to browse them on the band.
- **Status on your wrist.** The app updates the media title with feedback such as `[ ON ]` or `[ OFF ]`. With **Hijack Band Focus** enabled, Band Trigger can reclaim the media controls when another player is paused.
- **Experimental hardware actions.** Trigger the phone camera or start an audio recording using the band’s media controls.

---

### ⛽ Fuel Tracker

Fuel Tracker uses the **phone’s GPS** to track rides and the **motorcycle’s odometer** to account for distance you forgot to track. Trip history, fuel records and statistics are stored locally on the phone.

#### First-time setup

1. Open **About** and tap the **creator badge seven times in quick succession** to unlock Fuel Tracker.
2. Allow location access when prompted so the phone can track GPS trips.
3. Enter the motorcycle’s current odometer, tank capacity, reserve and estimated fuel economy in km/L.
4. For oil reminders, enter the odometer reading at the last oil change and the service interval in kilometers.
5. Tap **Save Config**, tap again when prompted, review the values and select **Confirm Save**.

#### Tracking rides and fuel

- **GPS trips.** Start and stop a ride from your wrist or use **Start Trip (GPS)** on the phone. Fuel Tracker records distance and duration, shows the arrival time, and updates estimated fuel and remaining range.
- **Accidental starts and Undo.** Set a minimum trip distance and peak speed to filter accidental activations. If a short ride was genuine, use **Add values** when offered in the notification. **Undo** lets you reverse a saved GPS trip.
- **Missed rides.** Enter the new dashboard reading under **Current Odometer (km)** and use **Save Config**. The added distance updates **Statistics**, estimated tank fuel and the kilometers remaining until the next oil change. Leave **Log to Trip History** checked to save the difference as a manual trip dated the day of the adjustment. Several missed rides entered together become one manual entry.
- **Full-tank refueling.** Open **Full Tank** and enter any two of liters pumped, price per liter and total paid. The app calculates the third. The distance between full tanks and the liters pumped give you actual km/L. You can keep your configured average for range estimates or choose to update it.
- **Oil maintenance.** See how many kilometers remain until the next change, receive reminders on the band and view a forecast based on your recent riding pace. After changing the oil, use **Reset Oil** to record the new starting point.

#### History and statistics

| Screen | What you can see |
| --- | --- |
| **Trip History** | Browse by month, with rides grouped by day. GPS trips include start and end times, duration, distance, average and peak speed, and estimated fuel cost. Manual adjustments are marked **Manual**. |
| **Trip tags** | Label rides yourself or create rules based on distance, time window and weekdays. Monthly tag totals show the distance and estimated fuel cost for categories such as `Work`. |
| **Statistics** | Switch between **Distance**, **Real km/L** and **Pump Spend**, with day, week, month and year views. **Pump Spend** uses recorded purchases. Trip costs use estimated fuel consumption. |

**New in v1.9.1:** **Cancel** and **Confirm Save** stay visible when the manual trip option appears. **Save Config** recognizes odometer increases of `0.1 km`. Manual history logging is selected by default, including for adjustments under `1 km`. Saving the displayed reading unchanged preserves the underlying GPS precision.

---

### ⌚ Compatibility

Developed and primarily tested with the **Samsung Galaxy Fit3**. Band Trigger installs on the **Android phone** and uses the wearable’s standard media controls. The same approach supports other smartbands and smartwatches that expose compatible controls. Available buttons, displayed text and vibration behavior can vary by device.

---

### 🛠️ Installation and everyday use

1. Download the latest `.apk` from [GitHub Releases](https://github.com/Dafaol/Band-Trigger/releases) and install it on your Android phone.
2. Open **Settings**. Enable **Hijack Band Focus** and grant notification access if you want Band Trigger to reclaim the band’s media controls. Enable calendar sync, camera or microphone access for the features you use.
3. For local IP webhooks on **Android 17+**, grant local network access when prompted.
4. Open **Automations** and tap **+**. Choose **HTTP Webhook** for a smart device, **Wake on LAN (PC)** for a computer, or **Alarm (Smartband)** or **Counter** for a routine. Use **Create Folder** to group related actions.
5. Pause other media on the phone, open the band’s media controls and use them to browse and run your automations.

[Smart Home Setup Tutorial](docs/SMART_HOME.md)

---

### 💻 Technical overview

- **Android UI.** Native Kotlin with `Settings`, `Automations` and `About` fragments, `ViewPager2` navigation, and `RecyclerView` with `ItemTouchHelper` for drag-and-drop ordering.
- **Wearable controls.** A foreground `MediaService` receives commands through Android’s `MediaSession` and publishes feedback through `MediaMetadata`. Notification access supports automatic media focus recovery.
- **Calendar.** Android `WorkManager` schedules background sync with the local `CalendarContract` provider.
- **Fuel data.** The phone handles GPS tracking and calculations. `SharedPreferences` stores settings and counters, monthly `trips_YYYY_MM.json` files hold trip history, and native `Canvas` charts display statistics.

---

### ☕ Support the project

Band Trigger is an independent project. Feature suggestions and feedback from people using other wearables are welcome.

[![Ko-fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/dafaolcreations)

---

---

<a id="portugues"></a>

## 🇧🇷 Português

### 💡 *“Smartbands foram feitas para contar passos e pular músicas. Eu decidi que elas podiam fazer mais.”*

O Band Trigger transforma os botões de mídia da smartband em controles para o celular Android. Pelo pulso, você pode acender uma lâmpada, ligar o PC, iniciar uma viagem por GPS ou consultar a autonomia da moto. O celular executa a ação e atualiza as informações na tela de mídia da pulseira.

---

### ✨ Automações

- **Webhooks para casa inteligente.** Envie requisições HTTP para um dispositivo na rede local, Home Assistant, IFTTT ou outro serviço que aceite webhooks.
- **Wake on LAN.** Ligue um PC compatível pelo pulso usando o endereço MAC da placa de rede.
- **Sincronização com o Google Agenda.** Transforme eventos das próximas 24 horas em alarmes da smartband, organizados em uma pasta dedicada. Cadastre os compromissos como **eventos** com horário de início. Tarefas e lembretes ficam fora da sincronização.
- **Alarmes da smartband.** Crie alarmes offline, escolha os dias de repetição e receba alertas por vibração até desarmar o alarme.
- **Contador persistente.** Faça a contagem pelo pulso e acompanhe o total em uma notificação no celular, com atalho para zerar.
- **Pastas e ordem personalizada.** Agrupe automações em pastas e arraste os itens para definir a ordem em que aparecem na pulseira.
- **Estado da automação no pulso.** O app atualiza o título da mídia com indicações como `[ ON ]` e `[ OFF ]`. Com **Hijack Band Focus** ativado, o Band Trigger pode reassumir os controles quando outro player é pausado.
- **Recursos experimentais de hardware.** Acione a câmera do celular ou inicie uma gravação de áudio pelos controles de mídia da pulseira.

---

### ⛽ Fuel Tracker

O Fuel Tracker usa o **GPS do celular** para acompanhar as viagens e o **odômetro da moto** para incluir os quilômetros que você esqueceu de rastrear. O histórico, os abastecimentos e as estatísticas ficam salvos localmente no celular.

#### Como ativar

1. Abra **About** e toque **sete vezes seguidas no cartão do criador** para liberar o Fuel Tracker.
2. Permita o acesso à localização quando solicitado para registrar viagens por GPS.
3. Informe o odômetro atual da moto, a capacidade do tanque, a reserva e o consumo médio estimado em km/L.
4. Para receber lembretes de óleo, informe a quilometragem da última troca e o intervalo entre trocas.
5. Toque em **Save Config**, toque novamente quando solicitado, confira os valores e selecione **Confirm Save**.

#### Viagens, abastecimentos e manutenção

- **Viagens por GPS.** Inicie e encerre a viagem pelo pulso ou use **Start Trip (GPS)** no celular. O Fuel Tracker registra distância e duração, mostra o horário de chegada e atualiza o combustível estimado e a autonomia restante.
- **Acionamento acidental e Undo.** Defina a distância mínima e a velocidade de pico mínima para filtrar acionamentos acidentais. Se um trajeto curto foi real, use **Add values** quando a opção aparecer na notificação. Com **Undo**, você pode desfazer uma viagem GPS salva.
- **Esqueceu de rastrear?** Digite a quilometragem do painel da moto em **Current Odometer (km)** e use **Save Config**. A diferença entra em **Statistics** e atualiza o combustível estimado e os quilômetros restantes até a troca de óleo. Deixe **Log to Trip History** marcado para registrar a diferença como viagem manual no dia da correção. Se você corrigir várias viagens de uma vez, elas aparecem como um único lançamento.
- **Abastecimento com tanque cheio.** Em **Full Tank**, preencha dois dos três valores: litros abastecidos, preço por litro e total pago. O app calcula o terceiro. A distância entre tanques cheios e os litros abastecidos permitem calcular a média real em km/L. Você pode manter a média configurada para estimar a autonomia ou optar por atualizá-la.
- **Troca de óleo.** Consulte os quilômetros restantes, receba lembretes na pulseira e veja a previsão da próxima troca com base no uso recente da moto. Depois de trocar o óleo, use **Reset Oil** para registrar a quilometragem da troca.

#### Histórico e estatísticas

| Tela | O que você encontra |
| --- | --- |
| **Trip History** | Navegação por mês, com viagens agrupadas por dia. Os registros de GPS incluem saída, chegada, duração, distância, velocidade média e de pico e custo estimado. Ajustes de odômetro aparecem como **Manual**. |
| **Etiquetas de viagem** | Marque trajetos manualmente ou crie regras por distância, faixa de horário e dia da semana. Os totais mensais mostram a distância e o custo estimado de cada categoria, como `Trabalho`. |
| **Statistics** | Consulte distância (**Distance**), média real de consumo (**Real km/L**) e gastos com abastecimento (**Pump Spend**) por dia, semana, mês ou ano. O gasto no posto vem dos abastecimentos registrados. O custo de cada viagem é uma estimativa de consumo. |

**Novidade da v1.9.1:** os botões **Cancel** e **Confirm Save** ficam visíveis quando aparece a opção de registrar uma viagem manual. O **Save Config** reconhece aumentos de `0,1 km`, e o lançamento no histórico vem marcado por padrão, inclusive para ajustes menores que `1 km`. Salvar a mesma leitura exibida preserva a precisão original do GPS.

---

### ⌚ Compatibilidade

Desenvolvido e testado principalmente com a **Samsung Galaxy Fit3**. O Band Trigger é instalado **no celular Android** e usa os controles de mídia da pulseira. Esse funcionamento permite usar outras smartbands e smartwatches com controles compatíveis. Os botões disponíveis, o texto exibido e a vibração podem variar conforme o modelo.

---

### 🛠️ Instalação e uso

1. Baixe o `.apk` mais recente em [Releases no GitHub](https://github.com/Dafaol/Band-Trigger/releases) e instale no celular Android.
2. Abra **Settings**. Ative **Hijack Band Focus** e conceda acesso às notificações se quiser que o Band Trigger reassuma os controles de mídia. Habilite a sincronização da agenda e as permissões de câmera ou microfone conforme os recursos que pretende usar.
3. Para webhooks com IP local no **Android 17 ou superior**, permita o acesso à rede local quando solicitado.
4. Abra **Automations** e toque em **+**. Escolha **HTTP Webhook** para um dispositivo inteligente, **Wake on LAN (PC)** para um computador, ou **Alarm (Smartband)** ou **Counter** para uma rotina. Use **Create Folder** para agrupar ações.
5. Pause outras mídias no celular, abra os controles de mídia da pulseira e use os botões para navegar pelas automações e executá-las.

[Tutorial de casa inteligente](docs/SMART_HOME.md)

---

### 💻 Visão técnica

- **Interface Android.** Kotlin nativo, com fragments para `Settings`, `Automations` e `About`, navegação por `ViewPager2` e reordenação por arrastar com `RecyclerView` e `ItemTouchHelper`.
- **Controles da pulseira.** O `MediaService` em primeiro plano recebe comandos pela `MediaSession` do Android e atualiza o visor por meio de `MediaMetadata`. O acesso às notificações auxilia na retomada automática dos controles de mídia.
- **Agenda.** O `WorkManager` agenda a sincronização periódica dos eventos locais pelo `CalendarContract`.
- **Dados do Fuel Tracker.** O celular faz o rastreamento GPS e os cálculos. As configurações e os contadores ficam em `SharedPreferences`, o histórico usa arquivos mensais `trips_YYYY_MM.json` e os gráficos são desenhados em `Canvas` nativo.

---

### ☕ Apoie o projeto

O Band Trigger é um projeto independente. Sugestões e relatos de quem usa outras pulseiras são bem-vindos.

[![Ko-fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/dafaolcreations)
