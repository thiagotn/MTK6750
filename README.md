# Análise e limpeza do player Android PA03 (MTK6750)

Registro do processo feito em 17/12/2026 em um ["Portable Android MP3/MP4 Player" comprado no AliExpress](https://pt.aliexpress.com/item/1005012293419334.html?spm=a2g0o.order_list.order_list_main.5.46a7caa4NwXPdZ&gatewayAdapt=glo2bra): análise de segurança, remoção de bloatware e instalação do app Ondas.

<img src="assets/device.jpeg" alt="Player PA03 rodando o app Ondas na tela de trending" width="360">

## Resumo

- Nenhum malware ativo foi encontrado.
- O firmware tem ganchos de backdoor embutidos e é assinado com chaves de teste públicas. Isso não tem conserto sem trocar o firmware.
- 28 apps de sistema foram removidos para o usuário atual; Amazon Music e Apple Music foram desinstalados.
- O Ondas 0.8.0 foi instalado e abre normalmente.
- Recomendação: usar o aparelho só para música, sem a conta Google principal nem senhas importantes.

## Hardware

Valores lidos do próprio aparelho via ADB, não do [anúncio](https://pt.aliexpress.com/item/1005012293419334.html?spm=a2g0o.order_list.order_list_main.5.46a7caa4NwXPdZ&gatewayAdapt=glo2bra).

| Item | Valor |
|---|---|
| Modelo | PA03 (fabricante declarado: `alps`, nome genérico da MediaTek) |
| Placa de referência | `k50v1_64_bsp` (projeto MediaTek para o MT6750) |
| SoC | MediaTek MT6750V/C (plataforma `mt6750`, hardware `mt6755`) |
| CPU | 8 núcleos Cortex-A53 de 64 bits, até 1,5 GHz; com AES, SHA-1 e SHA-2 por hardware |
| GPU | ARM Mali-T860, OpenGL ES 3.2 |
| RAM | 1,87 GB úteis (2 GB nominais), mais 1 GB de swap comprimido (zram) |
| Armazenamento interno | eMMC de 16 GB nominais: 2,6 GB sistema, 1,4 GB vendor, 9,4 GB dados |
| Cartão SD | slot microSD; ver [Teste do cartão SD](#teste-do-cartão-sd) |
| Tela | 480×640, 60 Hz, 210 dpi, multitoque |
| Wi‑Fi | conectado em 2,4 GHz (canal 11, 65 Mbps); suporte a 5 GHz não verificado |
| Bluetooth | presente, com Bluetooth LE |
| Rádio FM | presente (`/dev/fm`) |
| GPS | suporte declarado pelo firmware; não testado |
| Rede celular | modem LTE presente no SoC, mas sem slot de chip em uso (`SIM ABSENT`) |
| Câmeras | nenhuma (o sistema declara câmera, mas detecta 0 dispositivos) |
| Sensores | só acelerômetro |
| NFC | não tem |
| Bateria | Li‑ion; carga por USB a 5 V / 500 mA; capacidade de projeto não exposta |
| USB | modo host e acessório; ID `0e8d:201d` |

## Sistema operacional

| Item | Valor |
|---|---|
| Firmware | `FmOS_PA03wifiwx_2+16_V3.1_20260609` |
| Android | 10 (SDK 29), variante Go, build `QP1A.190711.020` |
| Base MediaTek | `alps-mp-q0.mp1-V9.122.1` |
| Data do build | 9 de junho de 2026 (host `blueshark04`, usuário `ms06`) |
| Tipo de build | `user`, declarado `release-keys` (na prática, chaves de teste; ver achados) |
| Fingerprint do sistema | `NODROPOUT/T25/T25:8.1.0/O11019/...` (declara Android 8.1 de outro aparelho) |
| Fingerprint do vendor | `alps/full_k50v1_64_bsp/k50v1_64_bsp:10/QP1A.190711.020/...` |
| Patch de segurança | 2020-08-05 |
| Kernel | Linux 3.18.119, aarch64 |
| Baseband | `MOLY.LR11.W1630.MD.MP.V191.4` |
| ABIs | `arm64-v8a`, `armeabi-v7a`, `armeabi` |
| Treble / VNDK | sim / 29 |
| Google | Play Store 18.8.16, Play Services 20.04.14 (Go), pacote GMS `10_202003.go` |
| Criptografia de `/data` | **desativada** (`ro.crypto.state=unencrypted`) |
| SELinux | Enforcing |
| Verified boot | `green`, bootloader travado |
| Root | não |
| Idioma / fuso de fábrica | en-US / America/Los_Angeles |

O armazenamento sem criptografia significa que quem tiver acesso físico ao aparelho consegue ler os dados direto da memória. É mais um motivo para não guardar contas importantes nele.

## Teste do cartão SD

**Resultado: o cartão é genuíno.** Os 32 GB anunciados existem de verdade e guardam dados corretamente.

| Item | Valor |
|---|---|
| Capacidade do sistema de arquivos | 30.523.392 KiB = 29,11 GiB = 31,26 GB |
| Sistema de arquivos | FAT32 (`vfat`), volume `60F1-72C7` |
| Dados gravados e conferidos | 29,09 GiB em 30 arquivos, 0 erros |
| Velocidade de escrita | ~14 MiB/s (29 GiB em 34 min 43 s) |
| Velocidade de leitura | ~68 MiB/s (29 GiB em 7 min 15 s, incluindo o cálculo do hash) |

A diferença entre "32 GB" e 29,11 GiB é só a unidade (decimal no anúncio, binária no sistema) mais a reserva do sistema de arquivos. É o esperado para um cartão de 32 GB.

### Como foi testado

O tamanho que o cartão declara não prova nada: cartões falsos declaram a capacidade anunciada e perdem ou sobrescrevem os dados além da capacidade real. O teste foi o mesmo princípio do `f3`/`h2testw`, feito pelo ADB:

1. O cartão estava vazio (640 KiB usados), então nada foi apagado.
2. O notebook gerou 29 arquivos de 1 GiB e um de 95 MiB, cada um com conteúdo pseudoaleatório único (AES-CTR com chave diferente por arquivo), e gravou direto no cartão até sobrar 16 MiB.
3. O SHA-256 de cada arquivo foi calculado no notebook durante o envio.
4. Depois de gravar tudo, o aparelho releu cada arquivo e calculou o SHA-256.
5. Os 30 hashes bateram.
6. Os arquivos de teste foram apagados; o cartão voltou a 640 KiB usados.

```sh
SD=/storage/60F1-72C7/f3test
# gravação (repetida para i = 1..30)
openssl enc -aes-256-ctr -pass pass:sdtest-$i -nosalt -md sha256 </dev/zero \
  | head -c 1073741824 \
  | tee >(sha256sum >> local.sha) \
  | adb exec-in sh -c "cat > $SD/$i.bin"
# verificação
adb shell "sha256sum $SD/$i.bin"
```

Limitações do teste:

- Os identificadores do cartão (fabricante, modelo, número de série) não puderam ser lidos sem root, então a marca não foi verificada.
- O último ~1 GiB relido pode ter vindo do cache de memória do aparelho em vez do cartão. Isso só esconderia um cartão falso com mais de ~28 GiB reais.
- A velocidade de escrita foi medida pelo USB 2.0 do aparelho e pode estar limitada por ele, não pelo cartão.

## Conexão

O ADB usado foi o do Android SDK já instalado no notebook: `~/Android/Sdk/platform-tools/adb`.

O que não funcionou:

- **Pela rede Wi‑Fi.** Ativar o modo desenvolvedor não abre o ADB pela rede. A porta 5555 estava fechada e nenhuma porta alta respondeu ao handshake do ADB.
- **Primeiro cabo USB.** Era só de carga: o aparelho nem aparecia no `lsusb`.

O que funcionou:

1. Configurações → Sobre o telefone → tocar 7 vezes em "Número da versão".
2. Opções do desenvolvedor → ligar **Depuração USB**.
3. Conectar com um cabo USB de dados e aceitar "Permitir depuração USB?".

```sh
export PATH=$PATH:~/Android/Sdk/platform-tools
adb devices -l
# 0123456789ABCDEF  device usb:1-3 product:PA03 model:PA03 device:PA03
```

Depois de um `adb reboot`, o ADB pode mostrar `no permissions`. Resolve com `adb kill-server && adb start-server`.

## Levantamento (somente leitura)

Comandos principais usados:

```sh
adb shell getprop                                   # propriedades do sistema
adb shell pm list packages -f -s                    # apps de sistema
adb shell pm list packages -f -3                    # apps de usuário
adb shell dumpsys package packages                  # assinaturas e permissões
adb shell dumpsys device_policy                     # administradores do dispositivo
adb shell settings get secure enabled_accessibility_services
adb shell settings get secure enabled_notification_listeners
adb shell ps -A                                     # processos
adb shell netstat -tlnup                            # conexões e portas
adb pull /system/.../Algum.apk                      # APKs para análise
apksigner verify --print-certs Algum.apk            # certificado de assinatura
dexdump -d classes.dex                              # desmontagem do código
```

Estado inicial: 162 apps de sistema e 3 de usuário (Amazon Music, Apple Music, Gboard).

## Achados de segurança

### 1. Gancho de controle remoto no firmware

O serviço de acessibilidade vinha ligado de fábrica para um app que não está instalado:

```
com.example.SystemDemo/com.example.SystemDemo.service.MyAccessibilityService
```

O firmware foi alterado em quatro lugares para dar tratamento especial a esse pacote e a dois outros (`bs.android.systemcontrol`, `top.xiewenwen.systemcontrol`), também ausentes:

| Componente | Alteração |
|---|---|
| `MtkSettingsProvider.apk` (`DatabaseHelper.loadSecureSettings`) | grava o serviço como acessibilidade ativada por padrão |
| `MtkSettings.apk` (`AccessibilitySettings.updateServicePreferences`) | trata `SystemDemo` e `top.xiewenwen.systemcontrol` à parte na lista de acessibilidade |
| `MtkSettings.apk` (`AppButtonsPreferenceController`, `AppStorageSettings`) | altera os botões de desinstalar/limpar dados para `SystemDemo` e `bs.android.systemcontrol` |
| `MtkLauncher3QuickStep.apk` (`SecondaryDropTarget.getUninstallTarget`) | trata os dois pacotes à parte ao arrastar para desinstalar |
| `services.jar` (`UriGrantsManagerService.checkGrantUriPermission`) | abre exceção de segurança para `com.example.SystemDemo.fileprovider` e `com.android.appstores.fileprovider` |

Consequência: um app instalado com o nome `com.example.SystemDemo` ganharia controle total da tela sem pedir permissão.

### 2. Chaves de teste públicas

O sistema declara `release-keys`, mas é assinado com as chaves de teste públicas do AOSP:

| Chave | SHA-256 do certificado |
|---|---|
| platform | `c8a2e9bccf597c2fb6dc66bee293fc13f2fc47ec77bc6b2b0d52c11f51192ab8` |
| testkey | `a40da80a59d170caa950cf15c18c454d47a39b26989d8b640ecd745ba71bf5dc` |

Qualquer APK assinado com a chave platform pode obter privilégio de sistema.

### 3. Componentes desatualizados

- Patch de segurança de agosto de 2020.
- Chrome e WebView na versão 80.0.3987.99.
- Google Play Services 20.04.14.

### 4. O que estava limpo

- Nenhum administrador de dispositivo, proxy ou conta configurada.
- Nenhum app de atualização OTA de terceiros.
- Nenhuma porta em escuta; as conexões ativas eram só com servidores do Google.
- Nenhuma URL suspeita nos APKs de sistema analisados.
- `com.custom.bluetooth` pede microfone e internet, mas o código é só um atalho para a tela de Bluetooth.
- Amazon Music e Apple Music vieram pré-carregados fora da Play Store. Os certificados declaram Amazon e Apple; as impressões digitais não foram conferidas contra as oficiais.

## Ações executadas

### Limpar o gancho de acessibilidade

```sh
adb shell settings delete secure enabled_accessibility_services
adb shell settings put secure accessibility_enabled 0
```

### Instalar o Ondas

```sh
adb install -r ~/Downloads/ondas-android/ondas-0.8.0.apk
```

Pacote `com.thiagotn.ondas`, versão 0.8.0. Abriu na tela de login sem crash.

### Remover apps de sistema

Remoção só para o usuário atual, com `adb shell pm uninstall --user 0 <pacote>`.

**Ferramentas de fábrica e engenharia**

- `com.teksun.factorytest`
- `com.mediatek.engineermode`
- `com.mediatek.emcamera`
- `com.mediatek.ygps`
- `com.mediatek.lbs.em2.ui`
- `com.mediatek.gnssdebugreport`
- `com.mediatek.atmwifimeta`
- `com.mediatek.sensorhub.ui`

**Restos de telefonia**

- `com.verizon.remoteSimlock`
- `com.android.cellbroadcastreceiver`
- `com.android.emergency`
- `com.mediatek.mms.appservice`
- `com.android.mms.service`
- `com.android.calllogbackup`

**Bloatware genérico**

- `com.android.protips`
- `com.android.egg`
- `com.android.dreams.basic`
- `com.android.bips`
- `com.android.printspooler`
- `com.google.android.printservice.recommendation`
- `com.android.providers.partnerbookmarks`
- `com.android.bookmarkprovider`
- `com.android.traceur`
- `com.mediatek.dataprotection`
- `com.google.android.feedback`
- `com.google.android.gms.location.history`
- `com.google.android.apps.restore`
- `com.custom.bluetooth`

### Desinstalar apps pré-carregados

```sh
adb uninstall com.amazon.mp3
adb uninstall com.apple.android.music
```

## Estado final

Verificado depois de um `adb reboot`:

| Item | Resultado |
|---|---|
| Boot | completo, sem crash registrado |
| Apps de usuário | Ondas e Gboard |
| Total de pacotes | 136 (eram 165) |
| Espaço livre em `/data` | 8,9 GB (eram 8,7 GB) |
| Gancho de acessibilidade | vazio |
| Ondas | processo inicia sem erro |
| Play Protect | ligado |

## Limitações

- O gancho do `SystemDemo` e as chaves de teste estão no firmware. Não dá para removê-los sem root ou outro firmware.
- Um **reset de fábrica** restaura o gancho de acessibilidade e todos os apps removidos. A limpeza teria que ser refeita.
- A análise cobriu os APKs com nomes ou comportamento fora do padrão, não todo o firmware. Bibliotecas nativas e binários de `/vendor` não foram inspecionados.

## Pendências manuais

1. Atualizar Chrome e Android System WebView pela Play Store.
2. Desligar a Depuração USB quando não for mais necessária.

## Como reverter

Restaurar um app de sistema removido:

```sh
adb shell cmd package install-existing <pacote>
```

Amazon Music e Apple Music precisam ser reinstalados pela Play Store.
