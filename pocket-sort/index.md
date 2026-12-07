---
layout: default
title: Pocket Sort Privacy Policy
permalink: /pocket-sort/
---

# Pocket Sort Privacy Policy

**Effective date: December 7 2026**

This policy applies to Pocket Sort for Android. Its Google Play name is Fever Shapes: Reflex. Package name: `com.pocketsort.game`.

<nav aria-label="Choose a language">
<a href="#english">English</a> |
<a href="#korean">한국어</a> |
<a href="#indonesian">Bahasa Indonesia</a> |
<a href="#portuguese">Português (Brasil)</a> |
<a href="#spanish">Español (Latinoamérica)</a> |
<a href="#hindi">हिन्दी</a> |
<a href="#delete-account">Delete account data</a>
</nav>

<a id="english"></a>
## English

### Information handled by the game

Pocket Sort stores game progress on your device. This can include scores and best scores for Endless and Sprint modes. It can also include coins and cosmetic items you own or equip. Your language and sound settings and music and vibration preferences and tutorial status are stored locally. The daily rewarded-ad counters for shop ads and double-reward ads are saved on the device. When you sign in your progress and these counters are also saved on the developer's ranking and progress server as described below. The game does not ask you to enter your real name or email address to play.

### Google Play Games Services

If you sign in with Google Play Games then Pocket Sort receives your Google Play Games player ID and a one-time server authorization code. The game sends the code to the developer's server. The server exchanges the code with Google only to confirm your player ID. The game also keeps your player ID on the device to keep each signed-in player's progress separate.

Earlier versions of the game synced progress through Google Play Games Saved Games. The current version reads that saved game once after sign-in to move your progress to the developer's server and does not write to it anymore. The game may still send best scores to the Google Play Games leaderboards for Endless and Sprint.

Google Play Games operates the sign-in screen. Pocket Sort does not receive your Google password or Google account email address through this sign-in flow. You can play as a guest without signing in. Guest progress stays only on your device.

### Ranking and progress server

The developer runs a ranking and progress server on Cloudflare Workers and Cloudflare D1. When you sign in the server stores the following information.

- A keyed one-way hash of your Google Play Games player ID. The server does not store the player ID itself.
- A display name. The server creates a random name and you can change it on the ranking screen.
- Your best score in each mode for each week and for all time and the time you reached it.
- The start and submit times of ranked runs. The server uses them to check that scores are valid.
- Your account progress: coins and owned or equipped cosmetic items and best scores and daily rewarded-ad counters. Each change has a random ID so that the server does not apply the same change twice.

Your display name and scores are shown to other players on the in-game ranking. Players who are not signed in can view the ranking. The game sends this information over HTTPS. Cloudflare processes your IP address and request data to deliver requests and protect the service. Server logs are kept for a few days for operation and abuse prevention.

You can log out in Settings. Logging out switches the device to a guest profile. Your account progress stays on the server and comes back when you log in again. When you log in any guest progress on the device is added to your account.

### Ads and privacy choices

Pocket Sort uses Google Mobile Ads (AdMob) for optional rewarded ads. It uses Google's User Messaging Platform to present consent or privacy choices when required. You choose whether to watch a rewarded ad.

When the advertising SDK is initialized or an ad is requested or shown Google may collect or share the device IP address and approximate region. It may process ad and app interactions such as app launches and ad taps and views. It may process diagnostics and device or account identifiers such as the Android advertising ID or app set ID. Google uses this information to deliver and measure ads and prevent fraud. Personalized advertising is subject to applicable consent choices and Google settings.

You can manage consent through privacy options shown in the game when required. You can also manage your Android advertising ID in Android settings. Google's handling of information is described in [Google's Privacy Policy](https://policies.google.com/privacy).

### Sharing and service providers

The developer does not sell personal information. Cloudflare hosts the developer's ranking and progress server and processes that data for the developer. Google receives information needed to provide Google Play Games and advertising services. Google and Cloudflare may process information in countries where their services operate. The relevant services are [Google Play Games Services](https://support.google.com/googleplay/answer/9130646) and [Google Mobile Ads](https://developers.google.com/admob/android/privacy/play-data-disclosure) and [Cloudflare](https://www.cloudflare.com/privacypolicy/).

<a id="delete-account"></a>
### Storage and deletion

Local game data remains on your device until you clear Pocket Sort storage or uninstall the app.

To delete your account data on the developer's server open **Settings** in the game and tap **Log out** in the Account row. Then tap **Delete account data** and confirm. The server immediately deletes your display name and scores and account progress and run records. The device then switches to an empty guest profile. If you cannot use the app you can request deletion by email at [mythe627@naver.com](mailto:mythe627@naver.com). Include your in-game display name. We complete email requests within 30 days.

If you do not delete your account the server keeps your account data while the game service operates. Weekly ranking records are deleted after 12 weeks. Run records are deleted after 2 days. Change IDs are deleted after 90 days. If an account was blocked for cheating the server keeps only the block marker after deletion so that the block stays in effect.

To delete Pocket Sort data held in your Google Play Games profile open your Play Games profile settings and use **Delete Play Games account and data** then **Delete individual game data**. Choose Pocket Sort. This may remove your cloud progress or leaderboard data. See [Google's instructions](https://support.google.com/googleplay/answer/9130646).

Google handles advertising and Play Games data under its own retention rules. If you email the developer we use your email address and message to answer the request. We retain that correspondence only as long as needed to resolve and manage the request unless a longer period is required by law. Contact us to request deletion of support correspondence.

### Children's privacy and changes

Pocket Sort does not ask players to submit personal details in the game. Google Play Games and advertising services may process information as described above. A parent or guardian who believes a child has sent personal information to the developer can contact us for review and deletion.

We may update this policy when the app or its data practices change. The latest effective date will appear at the top of this page.

### Contact

For privacy requests or questions email [mythe627@naver.com](mailto:mythe627@naver.com).

<a id="korean"></a>
## 한국어

### 앱이 처리하는 정보

Pocket Sort는 게임 진행 정보를 기기에 저장합니다. 여기에는 무한 모드와 스프린트 모드의 점수와 최고 기록이 포함될 수 있습니다. 코인과 보유하거나 장착한 꾸미기 아이템도 저장될 수 있습니다. 언어와 효과음 및 음악과 진동 설정과 튜토리얼 확인 상태는 기기에 저장합니다. 상점 광고와 보상 두 배 광고의 일일 사용 횟수도 기기에 저장합니다. 로그인하면 진행 정보와 이 횟수를 아래에 적은 개발자의 랭킹 및 진행 서버에도 저장합니다. 게임을 하려고 실명이나 이메일을 입력하지 않아도 됩니다.

### Google Play Games 서비스

Google Play Games로 로그인하면 Pocket Sort는 Google Play Games 플레이어 ID와 한 번만 쓰는 서버 인증 코드를 받습니다. 게임은 이 코드를 개발자의 서버로 보냅니다. 서버는 플레이어 ID를 확인하는 목적으로만 Google과 코드를 교환합니다. 게임은 로그인한 플레이어별 진행 정보를 구분하려고 기기에도 플레이어 ID를 보관합니다.

이전 버전은 Google Play Games 저장된 게임으로 진행 정보를 동기화했습니다. 현재 버전은 로그인 뒤 한 번만 저장된 게임을 읽어 진행 정보를 개발자의 서버로 옮기며 더 이상 저장된 게임에 쓰지 않습니다. 무한 모드와 스프린트 모드의 최고 점수는 Google Play Games 순위표에 계속 제출할 수 있습니다.

로그인 화면은 Google Play Games가 제공합니다. Pocket Sort는 이 로그인 과정에서 Google 비밀번호나 Google 계정 이메일을 받지 않습니다. 로그인하지 않고 게스트로 플레이할 수 있습니다. 게스트 진행 정보는 기기에만 남습니다.

### 랭킹 및 진행 서버

개발자는 Cloudflare Workers와 Cloudflare D1에서 랭킹 및 진행 서버를 운영합니다. 로그인하면 서버는 아래 정보를 저장합니다.

- Google Play Games 플레이어 ID를 비밀 키로 바꾼 단방향 해시 값입니다. 서버는 플레이어 ID 원문을 저장하지 않습니다.
- 표시 이름입니다. 서버가 무작위 이름을 만들고 랭킹 화면에서 바꿀 수 있습니다.
- 모드별 주간 최고 점수와 전체 기간 최고 점수 및 달성 시각입니다.
- 랭킹 판의 시작 시각과 제출 시각입니다. 서버는 점수가 올바른지 확인하는 데 사용합니다.
- 계정 진행 정보입니다. 코인과 보유하거나 장착한 꾸미기와 최고 기록과 광고 일일 사용 횟수가 포함됩니다. 같은 변경을 두 번 적용하지 않도록 변경마다 무작위 ID를 붙입니다.

표시 이름과 점수는 게임 안 랭킹에서 다른 플레이어에게 보입니다. 로그인하지 않은 플레이어도 랭킹을 볼 수 있습니다. 게임은 이 정보를 HTTPS로 보냅니다. Cloudflare는 요청 전달과 서비스 보호를 위해 IP 주소와 요청 정보를 처리합니다. 서버 로그는 운영과 부정 사용 방지를 위해 며칠 동안 보관합니다.

설정에서 로그아웃할 수 있습니다. 로그아웃하면 기기는 게스트로 바뀝니다. 계정 진행 정보는 서버에 남고 다시 로그인하면 돌아옵니다. 로그인할 때 기기에 있는 게스트 진행 정보는 계정에 더해집니다.

### 광고와 개인정보 선택

Pocket Sort는 선택형 보상형 광고에 Google Mobile Ads인 AdMob을 사용합니다. 필요한 경우 동의 화면과 개인정보 선택을 위해 Google User Messaging Platform을 사용합니다. 보상형 광고를 볼지는 사용자가 선택합니다.

광고 SDK가 초기화되거나 광고를 요청하거나 표시할 때 Google은 기기 IP 주소와 대략적인 지역을 수집하거나 공유할 수 있습니다. 앱 실행과 광고 누르기 및 시청 같은 앱과 광고 이용 정보도 처리할 수 있습니다. 진단 정보와 Android 광고 ID 및 앱 세트 ID 같은 기기 또는 계정 식별자를 처리할 수 있습니다. Google은 광고 제공과 측정 및 사기 방지에 이 정보를 사용합니다. 개인 맞춤 광고는 적용되는 동의와 Google 설정에 따릅니다.

필요한 경우 게임에 표시되는 개인정보 선택에서 동의를 관리할 수 있습니다. Android 설정에서도 광고 ID를 관리할 수 있습니다. Google의 정보 처리 방식은 [Google 개인정보처리방침](https://policies.google.com/privacy?hl=ko)에서 확인할 수 있습니다.

### 정보 공유와 서비스 제공자

개발자는 개인정보를 판매하지 않습니다. 개발자의 랭킹 및 진행 서버는 Cloudflare가 호스팅하며 Cloudflare는 개발자를 대신해 해당 정보를 처리합니다. Google Play Games와 광고 기능을 제공하는 데 필요한 정보는 Google에 전달됩니다. Google과 Cloudflare는 서비스가 운영되는 국가에서 정보를 처리할 수 있습니다. 관련 서비스는 [Google Play Games 서비스](https://support.google.com/googleplay/answer/9130646?hl=ko)와 [Google Mobile Ads](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=ko)와 [Cloudflare](https://www.cloudflare.com/ko-kr/privacypolicy/)입니다.

### 보관과 삭제

기기 내 게임 정보는 Pocket Sort 앱 저장공간을 삭제하거나 앱을 제거할 때까지 기기에 남습니다.

개발자 서버의 계정 데이터를 삭제하려면 게임의 **설정**을 열고 계정 줄의 **로그아웃**을 누릅니다. 이어서 **계정 데이터 삭제**를 누르고 확인합니다. 서버는 표시 이름과 점수와 계정 진행 정보와 판 기록을 바로 삭제합니다. 그 뒤 기기는 빈 게스트 상태로 바뀝니다. 앱을 사용할 수 없으면 [mythe627@naver.com](mailto:mythe627@naver.com)로 삭제를 요청할 수 있습니다. 게임 안 표시 이름을 함께 적어 주세요. 이메일 요청은 30일 안에 처리합니다.

계정을 삭제하지 않으면 서버는 게임 서비스를 운영하는 동안 계정 데이터를 보관합니다. 주간 랭킹 기록은 12주 뒤에 삭제합니다. 판 기록은 2일 뒤에 삭제합니다. 변경 ID는 90일 뒤에 삭제합니다. 부정행위로 차단된 계정은 삭제 뒤에도 차단이 유지되도록 차단 표시만 남깁니다.

Google Play Games 프로필에 저장된 Pocket Sort 정보를 삭제하려면 Play Games 프로필 설정에서 **Play Games 프로필 및 데이터 삭제**를 연 뒤 **개별 게임 데이터 삭제**에서 Pocket Sort를 선택합니다. 클라우드 진행 정보와 순위 기록이 삭제될 수 있습니다. 자세한 방법은 [Google 안내](https://support.google.com/googleplay/answer/9130646?hl=ko)를 확인해 주세요.

광고 및 Play Games 정보의 보관은 Google의 정책을 따릅니다. 개발자에게 이메일을 보내면 문의에 답변하기 위해 이메일 주소와 문의 내용을 처리합니다. 해당 내용은 문의 처리와 기록 관리에 필요한 동안만 보관하고 법률상 더 긴 보관이 필요한 경우에는 예외로 합니다. 이메일로 문의 기록의 삭제를 요청할 수 있습니다.

### 아동의 개인정보와 방침 변경

Pocket Sort 게임 화면은 이용자에게 개인정보를 직접 입력하도록 요구하지 않습니다. Google Play Games와 광고 서비스는 위에 적은 정보를 처리할 수 있습니다. 보호자는 아동이 개발자에게 개인정보를 보냈다고 생각하는 경우 검토와 삭제를 요청할 수 있습니다.

앱이나 정보 처리 방식이 바뀌면 이 방침을 갱신할 수 있습니다. 최신 시행일은 페이지 상단에 표시합니다.

### 문의

개인정보 문의와 요청은 [mythe627@naver.com](mailto:mythe627@naver.com)으로 보내 주세요.

<a id="indonesian"></a>
## Bahasa Indonesia

### Informasi yang diproses game

Pocket Sort menyimpan kemajuan game di perangkat Anda. Informasi ini dapat mencakup skor dan skor terbaik untuk mode Endless dan Sprint. Koin dan item kosmetik yang dimiliki atau dipakai juga dapat disimpan. Pilihan bahasa dan suara serta musik dan getaran serta status tutorial disimpan secara lokal. Jumlah harian iklan berhadiah di toko dan iklan hadiah ganda disimpan di perangkat. Saat Anda login kemajuan dan jumlah ini juga disimpan di server peringkat dan kemajuan milik pengembang seperti dijelaskan di bawah. Anda tidak perlu memasukkan nama asli atau alamat email untuk bermain.

### Layanan Google Play Games

Jika Anda login dengan Google Play Games maka Pocket Sort menerima ID pemain Google Play Games dan kode otorisasi server sekali pakai. Game mengirim kode tersebut ke server pengembang. Server menukar kode itu dengan Google hanya untuk memastikan ID pemain Anda. Game juga menyimpan ID pemain di perangkat untuk memisahkan kemajuan setiap pemain yang login.

Versi sebelumnya menyinkronkan kemajuan melalui Saved Games Google Play Games. Versi saat ini membaca saved game tersebut satu kali setelah login untuk memindahkan kemajuan ke server pengembang dan tidak lagi menulis ke sana. Game masih dapat mengirim skor terbaik ke papan peringkat Google Play Games untuk Endless dan Sprint.

Google Play Games menyediakan layar login. Pocket Sort tidak menerima sandi Google atau alamat email Akun Google melalui proses login ini. Anda dapat bermain sebagai tamu tanpa login. Kemajuan tamu hanya tersimpan di perangkat Anda.

### Server peringkat dan kemajuan

Pengembang menjalankan server peringkat dan kemajuan di Cloudflare Workers dan Cloudflare D1. Saat Anda login server menyimpan informasi berikut.

- Hash satu arah berkunci dari ID pemain Google Play Games. Server tidak menyimpan ID pemain itu sendiri.
- Nama tampilan. Server membuat nama acak dan Anda dapat mengubahnya di layar peringkat.
- Skor terbaik di setiap mode untuk setiap minggu dan sepanjang waktu serta waktu pencapaiannya.
- Waktu mulai dan waktu kirim ronde peringkat. Server memakainya untuk memeriksa bahwa skor valid.
- Kemajuan akun: koin dan item kosmetik yang dimiliki atau dipakai serta skor terbaik dan jumlah harian iklan berhadiah. Setiap perubahan memiliki ID acak agar server tidak menerapkan perubahan yang sama dua kali.

Nama tampilan dan skor Anda ditampilkan kepada pemain lain di peringkat dalam game. Pemain yang tidak login dapat melihat peringkat. Game mengirim informasi ini melalui HTTPS. Cloudflare memproses alamat IP dan data permintaan untuk mengirim permintaan dan melindungi layanan. Log server disimpan selama beberapa hari untuk operasional dan pencegahan penyalahgunaan.

Anda dapat logout di Setelan. Logout mengubah perangkat menjadi profil tamu. Kemajuan akun tetap ada di server dan kembali saat Anda login lagi. Saat Anda login kemajuan tamu di perangkat ditambahkan ke akun Anda.

### Iklan dan pilihan privasi

Pocket Sort menggunakan Google Mobile Ads (AdMob) untuk iklan berhadiah opsional. Jika diperlukan aplikasi menggunakan User Messaging Platform dari Google untuk menampilkan persetujuan atau pilihan privasi. Anda memilih apakah akan menonton iklan berhadiah.

Saat SDK iklan diinisialisasi atau iklan diminta atau ditampilkan Google dapat mengumpulkan atau membagikan alamat IP dan perkiraan wilayah perangkat. Google dapat memproses interaksi aplikasi dan iklan seperti membuka aplikasi dan mengetuk atau menonton iklan. Informasi diagnostik dan pengenal perangkat atau akun seperti ID iklan Android atau App Set ID juga dapat diproses. Google menggunakan informasi ini untuk menayangkan dan mengukur iklan serta mencegah penipuan. Iklan yang dipersonalisasi bergantung pada persetujuan dan setelan Google yang berlaku.

Anda dapat mengatur persetujuan melalui pilihan privasi dalam game jika pilihan tersebut diwajibkan. Anda juga dapat mengelola ID iklan di setelan Android. Lihat [Kebijakan Privasi Google](https://policies.google.com/privacy?hl=id).

### Berbagi informasi dan penyedia layanan

Pengembang tidak menjual informasi pribadi. Cloudflare menjadi host server peringkat dan kemajuan milik pengembang dan memproses data tersebut atas nama pengembang. Google menerima informasi yang diperlukan untuk menyediakan Google Play Games dan layanan iklan. Google dan Cloudflare dapat memproses informasi di negara tempat layanannya beroperasi. Layanan terkait adalah [Google Play Games Services](https://support.google.com/googleplay/answer/9130646?hl=id) dan [Google Mobile Ads](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=id) dan [Cloudflare](https://www.cloudflare.com/privacypolicy/).

### Penyimpanan dan penghapusan

Data game lokal tetap berada di perangkat sampai Anda menghapus penyimpanan Pocket Sort atau mencopot pemasangan aplikasi.

Untuk menghapus data akun di server pengembang buka **Setelan** di dalam game lalu ketuk **Keluar** pada baris Akun. Kemudian ketuk **Hapus data akun** dan konfirmasi. Server langsung menghapus nama tampilan dan skor dan kemajuan akun dan catatan ronde. Setelah itu perangkat beralih ke profil tamu kosong. Jika Anda tidak dapat memakai aplikasi Anda dapat meminta penghapusan melalui email ke [mythe627@naver.com](mailto:mythe627@naver.com). Sertakan nama tampilan Anda di dalam game. Kami menyelesaikan permintaan email dalam 30 hari.

Jika Anda tidak menghapus akun server menyimpan data akun selama layanan game beroperasi. Catatan peringkat mingguan dihapus setelah 12 minggu. Catatan ronde dihapus setelah 2 hari. ID perubahan dihapus setelah 90 hari. Jika akun diblokir karena curang server hanya menyimpan tanda blokir setelah penghapusan agar blokir tetap berlaku.

Untuk menghapus data Pocket Sort di profil Google Play Games buka setelan profil Play Games lalu pilih **Hapus profil dan data Play Games** kemudian **Hapus data game tertentu**. Pilih Pocket Sort. Kemajuan cloud atau data papan peringkat dapat ikut terhapus. Lihat [petunjuk Google](https://support.google.com/googleplay/answer/9130646?hl=id).

Google mengatur masa penyimpanan informasi iklan dan Play Games sesuai kebijakannya. Jika Anda mengirim email kepada pengembang kami menggunakan alamat email dan pesan Anda untuk menjawab permintaan. Kami menyimpan korespondensi hanya selama diperlukan untuk menangani permintaan kecuali hukum mewajibkan waktu yang lebih lama. Hubungi kami untuk meminta penghapusan korespondensi dukungan.

### Privasi anak dan perubahan

Pocket Sort tidak meminta pemain memasukkan detail pribadi di dalam game. Google Play Games dan layanan iklan dapat memproses informasi seperti yang dijelaskan di atas. Orang tua atau wali yang meyakini bahwa seorang anak telah mengirim informasi pribadi kepada pengembang dapat menghubungi kami untuk meminta pemeriksaan dan penghapusan.

Kami dapat memperbarui kebijakan ini jika aplikasi atau praktik datanya berubah. Tanggal berlaku terbaru akan dicantumkan di bagian atas halaman.

### Kontak

Untuk pertanyaan atau permintaan privasi kirim email ke [mythe627@naver.com](mailto:mythe627@naver.com).

<a id="portuguese"></a>
## Português (Brasil)

### Informações processadas pelo jogo

O Pocket Sort armazena o progresso do jogo no seu dispositivo. Isso pode incluir pontuações e recordes nos modos Endless e Sprint. Moedas e itens cosméticos que você possui ou equipa também podem ser armazenados. O idioma e as preferências de efeitos sonoros e música e vibração e o status do tutorial são guardados localmente. Os limites diários de anúncios da loja e de anúncios que dobram a recompensa são salvos no dispositivo. Quando você entra na conta o progresso e esses limites também são salvos no servidor de ranking e progresso do desenvolvedor conforme descrito abaixo. Você não precisa informar seu nome real ou e-mail para jogar.

### Serviços do Google Play Games

Se você entrar com o Google Play Games o Pocket Sort receberá seu ID de jogador do Google Play Games e um código de autorização de servidor de uso único. O jogo envia esse código ao servidor do desenvolvedor. O servidor troca o código com o Google somente para confirmar seu ID de jogador. O jogo também guarda o ID de jogador no dispositivo para separar o progresso de cada jogador conectado.

Versões anteriores sincronizavam o progresso pelo Saved Games do Google Play Games. A versão atual lê esse jogo salvo uma única vez após o login para levar seu progresso ao servidor do desenvolvedor e não grava mais nele. O jogo ainda pode enviar recordes para os placares do Google Play Games de Endless e Sprint.

O Google Play Games oferece a tela de login. O Pocket Sort não recebe sua senha do Google nem o e-mail da sua Conta do Google por esse login. Você pode jogar como convidado sem entrar na conta. O progresso de convidado fica somente no seu dispositivo.

### Servidor de ranking e progresso

O desenvolvedor mantém um servidor de ranking e progresso no Cloudflare Workers e no Cloudflare D1. Quando você entra na conta o servidor guarda as informações abaixo.

- Um hash unidirecional com chave do seu ID de jogador do Google Play Games. O servidor não guarda o próprio ID de jogador.
- Um nome de exibição. O servidor cria um nome aleatório e você pode mudá-lo na tela de ranking.
- Seu recorde em cada modo para cada semana e para todo o período e o momento em que foi alcançado.
- Os horários de início e envio das partidas ranqueadas. O servidor os usa para verificar se as pontuações são válidas.
- O progresso da conta: moedas e itens cosméticos possuídos ou equipados e recordes e limites diários de anúncios premiados. Cada alteração tem um ID aleatório para que o servidor não aplique a mesma alteração duas vezes.

Seu nome de exibição e suas pontuações aparecem para outros jogadores no ranking do jogo. Jogadores que não entraram na conta podem ver o ranking. O jogo envia essas informações por HTTPS. A Cloudflare processa seu endereço IP e os dados da solicitação para entregar solicitações e proteger o serviço. Os registros do servidor são mantidos por alguns dias para operação e prevenção de abusos.

Você pode sair da conta nas Configurações. Ao sair o dispositivo passa a usar um perfil de convidado. O progresso da conta continua no servidor e volta quando você entra novamente. Ao entrar na conta o progresso de convidado do dispositivo é somado à sua conta.

### Anúncios e escolhas de privacidade

O Pocket Sort usa o Google Mobile Ads (AdMob) para anúncios premiados opcionais. Quando necessário o jogo usa a User Messaging Platform do Google para apresentar consentimento ou escolhas de privacidade. Você escolhe se quer assistir a um anúncio premiado.

Quando o SDK de anúncios é inicializado ou quando um anúncio é solicitado ou exibido o Google pode coletar ou compartilhar o endereço IP e a região aproximada do dispositivo. O Google pode processar interações com o app e com anúncios como aberturas do app e toques ou visualizações de anúncios. Informações de diagnóstico e identificadores do dispositivo ou da conta como o ID de publicidade do Android ou o App Set ID também podem ser processados. O Google usa essas informações para exibir e medir anúncios e prevenir fraudes. Anúncios personalizados dependem do consentimento e das configurações do Google aplicáveis.

Você pode gerenciar o consentimento pelas opções de privacidade exibidas no jogo quando necessário. Também pode gerenciar o ID de publicidade nas configurações do Android. Consulte a [Política de Privacidade do Google](https://policies.google.com/privacy?hl=pt-BR).

### Compartilhamento e prestadores de serviço

O desenvolvedor não vende informações pessoais. A Cloudflare hospeda o servidor de ranking e progresso do desenvolvedor e processa esses dados em nome do desenvolvedor. O Google recebe as informações necessárias para oferecer o Google Play Games e os serviços de anúncios. O Google e a Cloudflare podem processar informações nos países onde seus serviços operam. Os serviços relacionados são [Google Play Games Services](https://support.google.com/googleplay/answer/9130646?hl=pt-BR) e [Google Mobile Ads](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=pt-BR) e [Cloudflare](https://www.cloudflare.com/pt-br/privacypolicy/).

### Armazenamento e exclusão

Os dados locais do jogo permanecem no dispositivo até você limpar o armazenamento do Pocket Sort ou desinstalar o app.

Para excluir os dados da sua conta no servidor do desenvolvedor abra **Configurações** no jogo e toque em **Sair** na linha Conta. Depois toque em **Excluir dados da conta** e confirme. O servidor exclui imediatamente seu nome de exibição e suas pontuações e o progresso da conta e os registros de partidas. Em seguida o dispositivo passa a usar um perfil de convidado vazio. Se você não puder usar o app pode pedir a exclusão por e-mail para [mythe627@naver.com](mailto:mythe627@naver.com). Informe seu nome de exibição no jogo. Atendemos pedidos por e-mail em até 30 dias.

Se você não excluir a conta o servidor mantém os dados da conta enquanto o serviço do jogo estiver em operação. Os registros semanais do ranking são excluídos após 12 semanas. Os registros de partidas são excluídos após 2 dias. Os IDs de alteração são excluídos após 90 dias. Se uma conta foi bloqueada por trapaça o servidor mantém somente a marca de bloqueio após a exclusão para que o bloqueio continue valendo.

Para excluir os dados do Pocket Sort no seu perfil do Google Play Games abra as configurações do perfil Play Games e escolha **Excluir perfil e dados do Play Games** e depois **Excluir dados de jogos individuais**. Escolha Pocket Sort. Isso pode remover o progresso na nuvem ou os dados do placar. Consulte as [instruções do Google](https://support.google.com/googleplay/answer/9130646?hl=pt-BR).

O Google define a retenção dos dados de anúncios e Play Games conforme as próprias políticas. Se você enviar um e-mail ao desenvolvedor usaremos seu endereço e sua mensagem para responder. Guardamos essa correspondência somente pelo tempo necessário para resolver e administrar a solicitação salvo quando a lei exigir um prazo maior. Entre em contato para pedir a exclusão das mensagens de suporte.

### Privacidade de crianças e alterações

O Pocket Sort não pede que jogadores informem dados pessoais no jogo. Os serviços do Google Play Games e de anúncios podem processar informações conforme descrito acima. Pais ou responsáveis que acreditam que uma criança enviou informações pessoais ao desenvolvedor podem entrar em contato para solicitar análise e exclusão.

Podemos atualizar esta política se o app ou as práticas de dados mudarem. A data de vigência mais recente ficará no início desta página.

### Contato

Para dúvidas ou solicitações de privacidade envie um e-mail para [mythe627@naver.com](mailto:mythe627@naver.com).

<a id="spanish"></a>
## Español (Latinoamérica)

### Información que procesa el juego

Pocket Sort guarda el progreso del juego en tu dispositivo. Puede incluir puntajes y récords de los modos Endless y Sprint. También puede guardar monedas y artículos cosméticos que tengas o equipes. El idioma y las preferencias de sonido y música y vibración y el estado del tutorial se guardan localmente. Los límites diarios de anuncios de la tienda y de anuncios que duplican la recompensa se guardan en el dispositivo. Cuando inicias sesión tu progreso y estos límites también se guardan en el servidor de ranking y progreso del desarrollador como se describe abajo. No necesitas ingresar tu nombre real ni tu correo electrónico para jugar.

### Servicios de Google Play Games

Si inicias sesión con Google Play Games Pocket Sort recibe tu ID de jugador de Google Play Games y un código de autorización de servidor de un solo uso. El juego envía ese código al servidor del desarrollador. El servidor intercambia el código con Google solo para confirmar tu ID de jugador. El juego también guarda tu ID de jugador en el dispositivo para separar el progreso de cada jugador conectado.

Las versiones anteriores sincronizaban el progreso mediante Saved Games de Google Play Games. La versión actual lee esa partida guardada una sola vez después de iniciar sesión para llevar tu progreso al servidor del desarrollador y ya no escribe en ella. El juego todavía puede enviar récords a las tablas de posiciones de Google Play Games de Endless y Sprint.

Google Play Games controla la pantalla de inicio de sesión. Pocket Sort no recibe tu contraseña de Google ni el correo de tu Cuenta de Google mediante este inicio de sesión. Puedes jugar como invitado sin iniciar sesión. El progreso de invitado queda solo en tu dispositivo.

### Servidor de ranking y progreso

El desarrollador opera un servidor de ranking y progreso en Cloudflare Workers y Cloudflare D1. Cuando inicias sesión el servidor guarda la siguiente información.

- Un hash unidireccional con clave de tu ID de jugador de Google Play Games. El servidor no guarda el ID de jugador en sí.
- Un nombre visible. El servidor crea un nombre aleatorio y puedes cambiarlo en la pantalla de ranking.
- Tu mejor puntaje en cada modo para cada semana y para todo el tiempo y el momento en que lo lograste.
- Las horas de inicio y envío de las partidas del ranking. El servidor las usa para comprobar que los puntajes sean válidos.
- El progreso de la cuenta: monedas y artículos cosméticos que tengas o equipes y récords y límites diarios de anuncios con recompensa. Cada cambio tiene un ID aleatorio para que el servidor no aplique el mismo cambio dos veces.

Tu nombre visible y tus puntajes se muestran a otros jugadores en el ranking del juego. Los jugadores que no iniciaron sesión pueden ver el ranking. El juego envía esta información por HTTPS. Cloudflare procesa tu dirección IP y los datos de la solicitud para entregar las solicitudes y proteger el servicio. Los registros del servidor se guardan unos días para la operación y la prevención de abusos.

Puedes cerrar sesión en Configuración. Al cerrar sesión el dispositivo pasa a un perfil de invitado. El progreso de la cuenta sigue en el servidor y vuelve cuando inicias sesión otra vez. Al iniciar sesión el progreso de invitado del dispositivo se suma a tu cuenta.

### Anuncios y opciones de privacidad

Pocket Sort usa Google Mobile Ads (AdMob) para mostrar anuncios opcionales con recompensa. Cuando sea necesario el juego usa User Messaging Platform de Google para mostrar opciones de consentimiento o privacidad. Tú eliges si quieres ver un anuncio con recompensa.

Cuando se inicializa el SDK de anuncios o se solicita o muestra un anuncio Google puede recopilar o compartir la dirección IP y la región aproximada del dispositivo. Puede procesar interacciones con la app y los anuncios como abrir la app y tocar o ver anuncios. También puede procesar diagnósticos e identificadores del dispositivo o la cuenta como el ID de publicidad de Android o el App Set ID. Google usa esta información para mostrar y medir anuncios y prevenir fraudes. Los anuncios personalizados dependen del consentimiento y de la configuración aplicable de Google.

Puedes administrar el consentimiento mediante las opciones de privacidad que se muestran en el juego cuando sean necesarias. También puedes administrar el ID de publicidad en la configuración de Android. Consulta la [Política de Privacidad de Google](https://policies.google.com/privacy?hl=es-419).

### Compartición y proveedores de servicios

El desarrollador no vende información personal. Cloudflare aloja el servidor de ranking y progreso del desarrollador y procesa esos datos en nombre del desarrollador. Google recibe la información necesaria para brindar Google Play Games y los servicios de anuncios. Google y Cloudflare pueden procesar información en los países donde operan sus servicios. Los servicios relacionados son [Google Play Games Services](https://support.google.com/googleplay/answer/9130646?hl=es-419) y [Google Mobile Ads](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=es-419) y [Cloudflare](https://www.cloudflare.com/es-la/privacypolicy/).

### Almacenamiento y eliminación

Los datos locales permanecen en tu dispositivo hasta que borres el almacenamiento de Pocket Sort o desinstales la app.

Para eliminar los datos de tu cuenta en el servidor del desarrollador abre **Configuración** en el juego y toca **Cerrar sesión** en la fila Cuenta. Luego toca **Eliminar datos de la cuenta** y confirma. El servidor elimina de inmediato tu nombre visible y tus puntajes y el progreso de la cuenta y los registros de partidas. Después el dispositivo pasa a un perfil de invitado vacío. Si no puedes usar la app puedes pedir la eliminación por correo a [mythe627@naver.com](mailto:mythe627@naver.com). Incluye tu nombre visible en el juego. Atendemos las solicitudes por correo en un plazo de 30 días.

Si no eliminas tu cuenta el servidor conserva los datos de la cuenta mientras el servicio del juego esté en funcionamiento. Los registros semanales del ranking se eliminan después de 12 semanas. Los registros de partidas se eliminan después de 2 días. Los ID de cambios se eliminan después de 90 días. Si una cuenta fue bloqueada por hacer trampa el servidor conserva solo la marca de bloqueo después de la eliminación para que el bloqueo siga vigente.

Para borrar los datos de Pocket Sort de tu perfil de Google Play Games abre la configuración de tu perfil de Play Games y elige **Eliminar perfil y datos de Play Games** y luego **Eliminar datos de juegos individuales**. Elige Pocket Sort. Esto puede borrar el progreso en la nube o los datos de la tabla de posiciones. Consulta las [instrucciones de Google](https://support.google.com/googleplay/answer/9130646?hl=es-419).

Google determina la retención de los datos de anuncios y Play Games según sus propias políticas. Si escribes al desarrollador por correo usaremos tu dirección y mensaje para responder. Conservaremos esa correspondencia solo durante el tiempo necesario para resolver y administrar la solicitud salvo que la ley exija un plazo mayor. Contáctanos para pedir que se eliminen los mensajes de soporte.

### Privacidad de menores y cambios

Pocket Sort no pide a los jugadores que ingresen datos personales en el juego. Los servicios de Google Play Games y de anuncios pueden procesar información como se describe arriba. Un padre o tutor que crea que un menor envió información personal al desarrollador puede contactarnos para pedir una revisión y eliminación.

Podemos actualizar esta política si cambia la app o la forma en que trata los datos. La fecha de vigencia más reciente aparecerá al comienzo de esta página.

### Contacto

Para consultas o solicitudes de privacidad escribe a [mythe627@naver.com](mailto:mythe627@naver.com).

<a id="hindi"></a>
## हिन्दी

### गेम द्वारा संभाली जाने वाली जानकारी

Pocket Sort आपकी डिवाइस पर गेम की प्रगति सहेजता है। इसमें Endless और Sprint मोड के स्कोर और सर्वश्रेष्ठ स्कोर शामिल हो सकते हैं। आपके सिक्के और खरीदे या लगाए गए कॉस्मेटिक आइटम भी सहेजे जा सकते हैं। भाषा और ध्वनि तथा संगीत और कंपन की पसंद और ट्यूटोरियल की स्थिति डिवाइस पर सहेजी जाती है। दुकान के विज्ञापनों और दोहरी इनाम वाले विज्ञापनों की दैनिक गिनती डिवाइस पर सहेजी जाती है। साइन इन करने पर आपकी प्रगति और ये गिनतियाँ नीचे बताए गए डेवलपर के रैंकिंग और प्रगति सर्वर पर भी सहेजी जाती हैं। खेलने के लिए आपको अपना असली नाम या ईमेल दर्ज करने की आवश्यकता नहीं है।

### Google Play Games सेवाएँ

यदि आप Google Play Games से साइन इन करते हैं तो Pocket Sort को आपका Google Play Games खिलाड़ी ID और एक बार उपयोग होने वाला सर्वर प्राधिकरण कोड मिलता है। गेम यह कोड डेवलपर के सर्वर को भेजता है। सर्वर केवल आपका खिलाड़ी ID पुष्टि करने के लिए Google के साथ कोड का आदान-प्रदान करता है। साइन इन किए गए प्रत्येक खिलाड़ी की प्रगति अलग रखने के लिए गेम डिवाइस पर भी खिलाड़ी ID रखता है।

पिछले संस्करण Google Play Games Saved Games से प्रगति सिंक करते थे। वर्तमान संस्करण साइन इन के बाद उस सेव को केवल एक बार पढ़कर आपकी प्रगति डेवलपर के सर्वर पर ले जाता है और अब उसमें नहीं लिखता। गेम अब भी Endless और Sprint के Google Play Games लीडरबोर्ड पर सर्वश्रेष्ठ स्कोर भेज सकता है।

साइन इन स्क्रीन Google Play Games उपलब्ध कराता है। इस साइन इन प्रक्रिया से Pocket Sort को आपका Google पासवर्ड या Google खाते का ईमेल नहीं मिलता। आप साइन इन किए बिना मेहमान के रूप में खेल सकते हैं। मेहमान प्रगति केवल आपकी डिवाइस पर रहती है।

### रैंकिंग और प्रगति सर्वर

डेवलपर Cloudflare Workers और Cloudflare D1 पर रैंकिंग और प्रगति सर्वर चलाता है। साइन इन करने पर सर्वर नीचे दी गई जानकारी सहेजता है।

- आपके Google Play Games खिलाड़ी ID का कुंजी वाला एकतरफ़ा हैश। सर्वर खिलाड़ी ID को स्वयं नहीं सहेजता।
- एक प्रदर्शित नाम। सर्वर एक यादृच्छिक नाम बनाता है और आप रैंकिंग स्क्रीन पर उसे बदल सकते हैं।
- हर मोड में हर सप्ताह का और सभी समय का सर्वश्रेष्ठ स्कोर और उसे पाने का समय।
- रैंक वाले राउंड के शुरू होने और भेजे जाने का समय। सर्वर इसका उपयोग स्कोर सही है यह जाँचने के लिए करता है।
- खाते की प्रगति: सिक्के और आपके या लगाए गए कॉस्मेटिक आइटम तथा सर्वश्रेष्ठ स्कोर और पुरस्कृत विज्ञापनों की दैनिक गिनती। हर बदलाव का एक यादृच्छिक ID होता है ताकि सर्वर एक ही बदलाव दो बार लागू न करे।

आपका प्रदर्शित नाम और स्कोर गेम की रैंकिंग में दूसरे खिलाड़ियों को दिखते हैं। जिन खिलाड़ियों ने साइन इन नहीं किया है वे भी रैंकिंग देख सकते हैं। गेम यह जानकारी HTTPS से भेजता है। Cloudflare अनुरोध पहुँचाने और सेवा की सुरक्षा के लिए आपका IP पता और अनुरोध डेटा संसाधित करता है। संचालन और दुरुपयोग रोकने के लिए सर्वर लॉग कुछ दिनों तक रखे जाते हैं।

आप सेटिंग में लॉग आउट कर सकते हैं। लॉग आउट करने पर डिवाइस मेहमान प्रोफ़ाइल में बदल जाती है। खाते की प्रगति सर्वर पर रहती है और फिर से लॉग इन करने पर लौट आती है। लॉग इन करते समय डिवाइस की मेहमान प्रगति आपके खाते में जोड़ दी जाती है।

### विज्ञापन और गोपनीयता विकल्प

Pocket Sort वैकल्पिक पुरस्कृत विज्ञापनों के लिए Google Mobile Ads (AdMob) का उपयोग करता है। आवश्यकता होने पर सहमति या गोपनीयता विकल्प दिखाने के लिए Google User Messaging Platform का उपयोग होता है। पुरस्कृत विज्ञापन देखना आपकी पसंद है।

विज्ञापन SDK शुरू होने पर या विज्ञापन माँगे जाने या दिखाए जाने पर Google डिवाइस का IP पता और अनुमानित क्षेत्र एकत्र या साझा कर सकता है। Google ऐप और विज्ञापन की गतिविधि जैसे ऐप खोलना और विज्ञापन पर टैप करना या उसे देखना संसाधित कर सकता है। निदान जानकारी और डिवाइस या खाते के पहचानकर्ता जैसे Android विज्ञापन ID या App Set ID भी संसाधित हो सकते हैं। Google इस जानकारी का उपयोग विज्ञापन दिखाने और उसका मापन करने तथा धोखाधड़ी रोकने के लिए करता है। व्यक्तिगत विज्ञापन लागू सहमति और Google सेटिंग पर निर्भर करते हैं।

जहाँ आवश्यक हो वहाँ गेम में दिखने वाले गोपनीयता विकल्पों से सहमति प्रबंधित की जा सकती है। Android सेटिंग में विज्ञापन ID भी नियंत्रित की जा सकती है। अधिक जानकारी के लिए [Google की गोपनीयता नीति](https://policies.google.com/privacy?hl=hi) देखें।

### जानकारी साझा करना और सेवा प्रदाता

डेवलपर व्यक्तिगत जानकारी नहीं बेचता। डेवलपर का रैंकिंग और प्रगति सर्वर Cloudflare पर होस्ट होता है और Cloudflare डेवलपर की ओर से वह डेटा संसाधित करता है। Google को Google Play Games और विज्ञापन सेवाएँ देने के लिए आवश्यक जानकारी मिलती है। Google और Cloudflare उन देशों में जानकारी संसाधित कर सकते हैं जहाँ उनकी सेवाएँ चलती हैं। संबंधित सेवाएँ [Google Play Games Services](https://support.google.com/googleplay/answer/9130646?hl=hi) और [Google Mobile Ads](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=hi) और [Cloudflare](https://www.cloudflare.com/privacypolicy/) हैं।

### संग्रहण और हटाना

गेम का स्थानीय डेटा आपकी डिवाइस पर तब तक रहता है जब तक आप Pocket Sort का ऐप डेटा साफ़ नहीं करते या ऐप अनइंस्टॉल नहीं करते।

डेवलपर के सर्वर से अपने खाते का डेटा हटाने के लिए गेम में **सेटिंग** खोलें और खाता पंक्ति में **लॉग आउट** पर टैप करें। फिर **खाता डेटा हटाएं** पर टैप करें और पुष्टि करें। सर्वर तुरंत आपका प्रदर्शित नाम और स्कोर और खाते की प्रगति और राउंड रिकॉर्ड हटा देता है। इसके बाद डिवाइस खाली मेहमान प्रोफ़ाइल में बदल जाती है। यदि आप ऐप का उपयोग नहीं कर सकते तो [mythe627@naver.com](mailto:mythe627@naver.com) पर ईमेल करके हटाने का अनुरोध कर सकते हैं। गेम में दिखने वाला अपना नाम लिखें। हम ईमेल अनुरोध 30 दिनों के भीतर पूरे करते हैं।

यदि आप खाता नहीं हटाते तो गेम सेवा चलने तक सर्वर खाते का डेटा रखता है। साप्ताहिक रैंकिंग रिकॉर्ड 12 सप्ताह बाद हटाए जाते हैं। राउंड रिकॉर्ड 2 दिन बाद हटाए जाते हैं। बदलाव ID 90 दिन बाद हटाए जाते हैं। धोखाधड़ी के कारण ब्लॉक किए गए खाते के लिए सर्वर हटाने के बाद केवल ब्लॉक का निशान रखता है ताकि ब्लॉक लागू रहे।

Google Play Games प्रोफ़ाइल में Pocket Sort का डेटा हटाने के लिए Play Games प्रोफ़ाइल सेटिंग खोलें। **Play Games प्रोफ़ाइल और डेटा हटाएँ** चुनें और फिर **अलग-अलग गेम का डेटा हटाएँ** चुनें। Pocket Sort चुनें। इससे क्लाउड प्रगति या लीडरबोर्ड डेटा हट सकता है। [Google के निर्देश](https://support.google.com/googleplay/answer/9130646?hl=hi) देखें।

विज्ञापन और Play Games जानकारी कितने समय रखी जाएगी यह Google की नीतियों पर निर्भर है। यदि आप डेवलपर को ईमेल करते हैं तो अनुरोध का उत्तर देने के लिए आपका ईमेल पता और संदेश उपयोग किया जाएगा। हम उस पत्राचार को अनुरोध पूरा करने और उसका प्रबंधन करने के लिए आवश्यक समय तक रखते हैं जब तक कानून अधिक समय रखने की माँग न करे। सहायता संदेश हटाने का अनुरोध करने के लिए हमसे संपर्क करें।

### बच्चों की गोपनीयता और बदलाव

Pocket Sort गेम में खिलाड़ियों से निजी जानकारी दर्ज करने को नहीं कहता। Google Play Games और विज्ञापन सेवाएँ ऊपर बताई गई जानकारी संसाधित कर सकती हैं। यदि माता-पिता या अभिभावक को लगता है कि किसी बच्चे ने डेवलपर को निजी जानकारी भेजी है तो वे जाँच और हटाने के लिए हमसे संपर्क कर सकते हैं।

ऐप या डेटा प्रथाओं में बदलाव होने पर हम इस नीति को अपडेट कर सकते हैं। नवीनतम प्रभावी तारीख इस पृष्ठ के शीर्ष पर दिखाई जाएगी।

### संपर्क

गोपनीयता से जुड़े सवाल या अनुरोध [mythe627@naver.com](mailto:mythe627@naver.com) पर भेजें।
