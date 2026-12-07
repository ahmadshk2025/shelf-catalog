# Catalog report

Generated: 2026-12-07T15:43:03.934Z

## Counts

- Apps in source/apps.json: 559 (519 free, 40 paid)
- Free apps checked on GitHub this run: 518
- Free apps taken from the 30-day cache: 1
- Free apps kept from an older check because GitHub could not be reached: 0
- **Published apps: 518** (478 free, 40 paid)
- Dropped: 41
- Popular apps: 29
- Websites filled in from winget manifests: 435
- Sizes filled in (--sizes was off): 0
- HTTP requests to GitHub: 2006, retries: 0, rate-limit waits: 0
- Previously published apps: 520

### Apps per category

- Browsers: 17
- Media: 62
- Dev Tools: 170
- Gaming: 33
- Utilities: 174
- Communication: 28
- Design: 34

## Icons

Free apps with an icon file, by where it came from (478 free apps are published):

- From source/icons-manual (hand-picked): 0
- From the winget manifest: 0
- From the website favicon: 217
- No icon (letter tile in the app): 261
- Paid apps never get an icon: 40
- This run: 208 kept from the cache (90-day rule, apps without icon: 30 days), 9 downloaded, 175 download requests, 0 could not be checked and are tried again next run
- Candidates rejected by the quality gate or safety rules: dimensions: 117, not-png: 32; favicons equal to the service default icon: 0
- Icons folder: 541 KB of 50 MB (files over 200000 bytes are never used)
- Favicon default-icon check: ok, SHA-256 59bfe9bc385ad69f

### The 50 most popular apps without an icon

| Rank | App id | Name | Why there is no icon |
|---|---|---|---|
| 4 | 7zip | 7-Zip | manifest: no png icon listed; favicon: rejected (16x16 is outside 64..512 pixels) |
| 7 | spotify | Spotify | manifest: no png icon listed; favicon: rejected (48x48 is outside 64..512 pixels) |
| 9 | zoom | Zoom | manifest: no png icon listed; favicon: rejected (32x32 is outside 64..512 pixels) |
| 16 | git | Git | manifest: no png icon listed; favicon: the service has no icon |
| 18 | epic-games | Epic Games | manifest: no png icon listed; favicon: rejected (48x48 is outside 64..512 pixels) |
| 20 | slacktechnologies-slack | Slack | manifest: no png icon listed; favicon: rejected (35x34 is outside 64..512 pixels) |
| 21 | nodejs-lts | Node.js LTS | manifest: no png icon listed; favicon: rejected (32x32 is outside 64..512 pixels) |
| 22 | powertoys | PowerToys | manifest: no png icon listed; favicon: github.com is a shared site (github.com), its favicon is not the app's logo |
| 25 | everything | Everything | manifest: no png icon listed; favicon: rejected (32x32 is outside 64..512 pixels) |
| 26 | qbittorrent-qbittorrent | qBittorrent | manifest: no png icon listed; favicon: rejected (no PNG signature) |
| 27 | adobe-acrobat-reader-64-bit | Adobe Acrobat Reader | manifest: no png icon listed; favicon: no usable https website |
| 28 | thedocumentfoundation-libreoffice | LibreOffice | manifest: no png icon listed; favicon: rejected (32x32 is outside 64..512 pixels) |
| 29 | gimp-gimp-3 | GIMP | manifest: no png icon listed; favicon: the service has no icon |

To fix one, put a PNG at `source/icons-manual/<app id>.png` (see README.md).

## Dropped entries

| App id | Name | winget id | Why |
|---|---|---|---|
| vivalditechnologies-vivaldi | Vivaldi | VivaldiTechnologies.Vivaldi | winget id not found: no manifest folder manifests/v/VivaldiTechnologies/Vivaldi |
| floorp-floorp | Floorp | Floorp.Floorp | winget id not found: no manifest folder manifests/f/Floorp/Floorp |
| mullvad-mullvadbrowser | Mullvad Browser | Mullvad.MullvadBrowser | winget id not found: no manifest folder manifests/m/Mullvad/MullvadBrowser |
| whatsapp-whatsapp | WhatsApp | WhatsApp.WhatsApp | winget id not found: no manifest folder manifests/w/WhatsApp/WhatsApp |
| microsoft-skype | Skype | Microsoft.Skype | winget id not found: no manifest folder manifests/m/Microsoft/Skype |
| viber-viber | Viber | Viber.Viber | winget id not found: no manifest folder manifests/v/Viber/Viber |
| line-line | LINE | LINE.LINE | winget id not found: no manifest folder manifests/l/LINE/LINE |
| wire-wire | Wire | Wire.Wire | winget id not found: no manifest folder manifests/w/Wire/Wire (similar id exists: wire.wire) |
| meetfranz-franz | Franz | Meetfranz.Franz | winget id not found: no manifest folder manifests/m/Meetfranz/Franz |
| chatterino-chatterino | Chatterino | Chatterino.Chatterino | winget id not found: no manifest folder manifests/c/Chatterino/Chatterino |
| ringcentral-ringcentral | RingCentral | RingCentral.RingCentral | winget id not found: no manifest folder manifests/r/RingCentral/RingCentral |
| kong-insomnia | Insomnia | Kong.Insomnia | winget id not found: no manifest folder manifests/k/Kong/Insomnia |
| gradle-gradle | Gradle | Gradle.Gradle | winget id not found: no manifest folder manifests/g/Gradle/Gradle |
| doxygen-doxygen | Doxygen | Doxygen.Doxygen | winget id not found: no manifest folder manifests/d/Doxygen/Doxygen |
| jesseduffield-lazydocker | lazydocker | JesseDuffield.lazydocker | winget id not found: no manifest folder manifests/j/JesseDuffield/lazydocker (similar id exists: JesseDuffield.Lazydocker) |
| supabase-cli | Supabase CLI | Supabase.CLI | winget id not found: no manifest folder manifests/s/Supabase/CLI |
| ngrok-ngrok | ngrok | Ngrok.Ngrok | only arm64 installers (version 3.39.13) |
| microsoft-azuredatastudio | Azure Data Studio | Microsoft.AzureDataStudio | winget id not found: no manifest folder manifests/m/Microsoft/AzureDataStudio |
| beekeeperstudio-beekeeperstudio | Beekeeper Studio | BeekeeperStudio.BeekeeperStudio | winget id not found: no manifest folder manifests/b/BeekeeperStudio/BeekeeperStudio |
| thonny-thonny | Thonny | Thonny.Thonny | winget id not found: no manifest folder manifests/t/Thonny/Thonny |
| codeium-windsurf | Windsurf | Codeium.Windsurf | winget id not found: no manifest folder manifests/c/Codeium/Windsurf |
| timkosse-filezilla-client | FileZilla | TimKosse.FileZilla.Client | winget id not found: no manifest folder manifests/t/TimKosse/FileZilla/Client |
| iterate-cyberduck | Cyberduck | iterate.Cyberduck | winget id not found: no manifest folder manifests/i/iterate/Cyberduck (similar id exists: Iterate.Cyberduck) |
| marticliment-unigetui | UniGetUI | MartiCliment.UniGetUI | winget id not found: no installer manifest in the newest 1 version folder(s) of manifests/m/MartiCliment/UniGetUI |
| insecure-npcap | Npcap | Insecure.Npcap | winget id not found: no manifest folder manifests/i/Insecure/Npcap |
| tidal-tidal | TIDAL | TIDAL.TIDAL | winget id not found: no manifest folder manifests/t/TIDAL/TIDAL |
| amazon-amazonmusic | Amazon Music | Amazon.AmazonMusic | winget id not found: no manifest folder manifests/a/Amazon/AmazonMusic |
| musicbee-musicbee | MusicBee | MusicBee.MusicBee | winget id not found: no manifest folder manifests/m/MusicBee/MusicBee |
| blackmagicdesign-davinciresolve | DaVinci Resolve | BlackmagicDesign.DaVinciResolve | winget id not found: no manifest folder manifests/b/BlackmagicDesign/DaVinciResolve |
| mifi-lossless-cut | LosslessCut | mifi.lossless-cut | winget id not found: no manifest folder manifests/m/mifi/lossless-cut |
| streamlabs-streamlabsdesktop | Streamlabs Desktop | Streamlabs.StreamlabsDesktop | winget id not found: no manifest folder manifests/s/Streamlabs/StreamlabsDesktop |
| kde-digikam | digiKam | KDE.digikam | winget id not found: no manifest folder manifests/k/KDE/digikam (similar id exists: KDE.digiKam) |
| pencil2d-pencil2d | Pencil2D | Pencil2D.Pencil2D | winget id not found: no manifest folder manifests/p/Pencil2D/Pencil2D |
| nvidia-nvidiaapp | NVIDIA App | Nvidia.NvidiaApp | winget id not found: no manifest folder manifests/n/Nvidia/NvidiaApp |
| nvidia-geforceexperience | GeForce Experience | Nvidia.GeForceExperience | winget id not found: no manifest folder manifests/n/Nvidia/GeForceExperience |
| ryochan7-ds4windows | DS4Windows | Ryochan7.DS4Windows | winget id not found: no manifest folder manifests/r/Ryochan7/DS4Windows |
| pcloud-pclouddrive | pCloud | pCloud.pCloudDrive | winget id not found: no manifest folder manifests/p/pCloud/pCloudDrive |
| freefilesync-freefilesync | FreeFileSync | FreeFileSync.FreeFileSync | winget id not found: no manifest folder manifests/f/FreeFileSync/FreeFileSync |
| anydesksoftwaregmbh-anydesk | AnyDesk | AnyDeskSoftwareGmbH.AnyDesk | winget id not found: no manifest folder manifests/a/AnyDeskSoftwareGmbH/AnyDesk |
| rustdesk-rustdesk | RustDesk | RustDesk.RustDesk | winget id not found: no manifest folder manifests/r/RustDesk/RustDesk |
| microsoft-powertoys-preview | PowerToys Preview | Microsoft.PowerToys.Preview | winget id not found: no manifest folder manifests/m/Microsoft/PowerToys/Preview |

## Popular ranks without an app

- WhatsApp (rank 11)

## Changed entries

Ids and winget ids are never changed by the script. Only optional fields are filled in:

<details><summary>435 change(s)</summary>

- microsoft-edge: website set from the manifest: https://www.microsoft.com/en-us/edge
- opera-opera: website set from the manifest: https://www.opera.com/browsers/opera
- opera-operagx: website set from the manifest: https://www.opera.com/gx
- torproject-torbrowser: website set from the manifest: https://www.torproject.org/
- mozilla-firefox-esr: website set from the manifest: https://www.mozilla.org/firefox/enterprise/
- waterfox-waterfox: website set from the manifest: https://www.waterfox.net/
- librewolf-librewolf: website set from the manifest: https://librewolf.net/
- zen-team-zen-browser: website set from the manifest: https://zen-browser.app/
- thebrowsercompany-arc: website set from the manifest: https://arc.net/
- yandex-browser: website set from the manifest: https://browser.yandex.com/
- duckduckgo-desktopbrowser: website set from the manifest: https://duckduckgo.com/windows
- moonchildproductions-palemoon: website set from the manifest: https://www.palemoon.org/download.shtml
- eloston-ungoogled-chromium: website set from the manifest: https://github.com/ungoogled-software/ungoogled-chromium-windows/releases
- mozilla-firefox-developeredition: website set from the manifest: https://www.mozilla.org/firefox/developer/
- microsoft-teams: website set from the manifest: https://www.microsoft.com/microsoft-teams/group-chat-software
- slacktechnologies-slack: website set from the manifest: https://slack.com/
- openwhispersystems-signal: website set from the manifest: https://www.signal.org/
- mozilla-thunderbird: website set from the manifest: https://www.thunderbird.net/
- element-element: website set from the manifest: https://element.io/download
- mattermost-mattermostdesktop: website set from the manifest: https://mattermost.com/apps/
- tencent-wechat: website set from the manifest: https://windows.weixin.qq.com/?lang=en_US
- tencent-qq: website set from the manifest: https://im.qq.com/pcqq
- teamspeaksystems-teamspeakclient: website set from the manifest: https://www.teamspeak.com/en/
- mumble-mumble-client: website set from the manifest: https://www.mumble.info/
- pidgin-pidgin: website set from the manifest: https://pidgin.im/
- zulip-zulip: website set from the manifest: https://zulip.com/apps/
- beeper-beeper: website set from the manifest: https://www.beeper.com/download
- ferdium-ferdium: website set from the manifest: https://github.com/ferdium/ferdium-app
- emclient-emclient: website set from the manifest: https://www.emclient.com/
- foundry376-mailspring: website set from the manifest: https://www.getmailspring.com/
- proton-protonmail: website set from the manifest: https://proton.me/mail
- tutanota-tutanota: website set from the manifest: https://github.com/tutao/tutanota
- postbox-postbox: website set from the manifest: https://www.postbox-inc.com/
- belledonnecommunications-linphone: website set from the manifest: https://linphone.org/
- bytedance-lark: website set from the manifest: https://www.larksuite.com/en_us/download
- hexchat-hexchat: website set from the manifest: https://hexchat.github.io/
- keybase-keybase: website set from the manifest: https://keybase.io/
- openjs-nodejs: website set from the manifest: https://nodejs.org/
- github-githubdesktop: website set from the manifest: https://github.com/apps/desktop
- github-cli: website set from the manifest: https://cli.github.com/
- github-gitlfs: website set from the manifest: https://github.com/git-lfs
- microsoft-powershell: website set from the manifest: https://microsoft.com/PowerShell
- jetbrains-intellijidea-community: website set from the manifest: https://www.jetbrains.com/idea
- jetbrains-pycharm-community: website set from the manifest: https://www.jetbrains.com/pycharm/
- jetbrains-toolbox: website set from the manifest: https://www.jetbrains.com/toolbox-app/
- google-androidstudio: website set from the manifest: https://developer.android.com/studio
- docker-dockerdesktop: website set from the manifest: https://www.docker.com/products/docker-desktop
- postman-postman: website set from the manifest: https://www.postman.com/downloads/
- bruno-bruno: website set from the manifest: https://www.usebruno.com/
- sublimehq-sublimetext-4: website set from the manifest: https://www.sublimetext.com/
- sublimehq-sublimemerge: website set from the manifest: https://www.sublimemerge.com/
- neovim-neovim: website set from the manifest: https://neovim.io/
- gnu-emacs: website set from the manifest: https://www.gnu.org/software/emacs/
- microsoft-visualstudio-2022-community: website set from the manifest: https://visualstudio.microsoft.com/
- microsoft-visualstudio-2022-buildtools: website set from the manifest: https://visualstudio.microsoft.com/
- microsoft-dotnet-sdk-8: website set from the manifest: https://dotnet.microsoft.com/
- microsoft-dotnet-sdk-9: website set from the manifest: https://dotnet.microsoft.com/
- microsoft-dotnet-sdk-10: website set from the manifest: https://dotnet.microsoft.com/
- microsoft-dotnet-runtime-8: website set from the manifest: https://dotnet.microsoft.com/
- microsoft-dotnet-desktopruntime-8: website set from the manifest: https://dotnet.microsoft.com/
- microsoft-dotnet-desktopruntime-9: website set from the manifest: https://dotnet.microsoft.com/
- microsoft-dotnet-desktopruntime-10: website set from the manifest: https://dotnet.microsoft.com/
- microsoft-dotnet-aspnetcore-8: website set from the manifest: https://dotnet.microsoft.com/
- microsoft-dotnet-hostingbundle-8: website set from the manifest: https://dotnet.microsoft.com/
- golang-go: website set from the manifest: https://go.dev/dl/
- rustlang-rustup: website set from the manifest: https://rust-lang.github.io/rustup/
- php-php-8-4: website set from the manifest: https://php.net/
- strawberryperl-strawberryperl: website set from the manifest: https://strawberryperl.com/
- denoland-deno: website set from the manifest: https://deno.com/
- oven-sh-bun: website set from the manifest: https://bun.sh/
- pnpm-pnpm: website set from the manifest: https://pnpm.io/
- yarn-yarn: website set from the manifest: https://yarnpkg.com/
- astral-sh-uv: website set from the manifest: https://github.com/astral-sh/uv
- astral-sh-ruff: website set from the manifest: https://github.com/astral-sh
- eclipseadoptium-temurin-8-jdk: website set from the manifest: https://adoptium.net/
- eclipseadoptium-temurin-11-jdk: website set from the manifest: https://adoptium.net/
- eclipseadoptium-temurin-17-jdk: website set from the manifest: https://adoptium.net/
- eclipseadoptium-temurin-21-jdk: website set from the manifest: https://adoptium.net/
- eclipseadoptium-temurin-25-jdk: website set from the manifest: https://adoptium.net/
- microsoft-openjdk-21: website set from the manifest: https://www.microsoft.com/openjdk
- amazon-corretto-21-jdk: website set from the manifest: https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/what-is-corretto-21.html
- azul-zulu-21-jdk: website set from the manifest: https://www.azul.com/downloads/?version=java-21-lts&os=windows&package=jdk#zulu
- oracle-javaruntimeenvironment: website set from the manifest: https://www.oracle.com/
- kitware-cmake: website set from the manifest: https://cmake.org/
- ninja-build-ninja: website set from the manifest: https://github.com/ninja-build/ninja
- llvm-llvm: website set from the manifest: https://llvm.org/
- msys2-msys2: website set from the manifest: https://github.com/msys2/msys2-installer
- cygwin-cygwin: website set from the manifest: https://www.cygwin.com/
- nasm-nasm: website set from the manifest: https://www.nasm.us/
- graphviz-graphviz: website set from the manifest: https://graphviz.org/download
- johnmacfarlane-pandoc: website set from the manifest: https://pandoc.org/
- miktex-miktex: website set from the manifest: https://miktex.org/download
- texstudio-texstudio: website set from the manifest: https://www.texstudio.org/
- typst-typst: website set from the manifest: https://typst.app/
- hugo-hugo-extended: website set from the manifest: https://gohugo.io/
- microsoft-wsl: website set from the manifest: https://learn.microsoft.com/windows/wsl/
- canonical-ubuntu-2404: website set from the manifest: https://ubuntu.com/desktop/wsl
- oracle-virtualbox: website set from the manifest: https://www.virtualbox.org/
- canonical-multipass: website set from the manifest: https://github.com/canonical/multipass
- softwarefreedomconservancy-qemu: website set from the manifest: https://qemu.weilnetz.de/
- hashicorp-vagrant: website set from the manifest: https://developer.hashicorp.com/vagrant
- hashicorp-terraform: website set from the manifest: https://github.com/hashicorp/terraform
- hashicorp-packer: website set from the manifest: https://developer.hashicorp.com/packer
- kubernetes-kubectl: website set from the manifest: https://kubernetes.io/docs/reference/kubectl/
- kubernetes-minikube: website set from the manifest: https://minikube.sigs.k8s.io/docs
- helm-helm: website set from the manifest: https://helm.sh/
- kubernetes-kind: website set from the manifest: https://kind.sigs.k8s.io/
- derailed-k9s: website set from the manifest: https://github.com/derailed/k9s
- mirantis-lens: website set from the manifest: https://k8slens.dev/download
- redhat-podman: website set from the manifest: https://podman.io/
- redhat-podman-desktop: website set from the manifest: https://github.com/containers/podman-desktop
- suse-rancherdesktop: website set from the manifest: https://rancherdesktop.io/
- jesseduffield-lazygit: website set from the manifest: https://github.com/jesseduffield/lazygit
- amazon-awscli: website set from the manifest: https://aws.amazon.com/cli/
- microsoft-azurecli: website set from the manifest: https://docs.microsoft.com/en-us/cli/azure/
- google-cloudsdk: website set from the manifest: https://cloud.google.com/sdk
- pulumi-pulumi: website set from the manifest: https://www.pulumi.com/
- gruntwork-terragrunt: website set from the manifest: https://github.com/gruntwork-io/terragrunt/releases/tag/v1.1.6
- heroku-herokucli: website set from the manifest: https://devcenter.heroku.com/articles/heroku-cli
- cloudflare-cloudflared: website set from the manifest: https://try.cloudflare.com/
- microsoft-azure-storageexplorer: website set from the manifest: https://azure.microsoft.com/en-us/features/storage-explorer
- microsoft-azure-functionscoretools: website set from the manifest: https://github.com/Azure/azure-functions-core-tools
- microsoft-bicep: website set from the manifest: https://github.com/Azure/bicep
- microsoft-azure-azcopy-10: website set from the manifest: https://github.com/Azure/azure-storage-azcopy
- microsoft-nuget: website set from the manifest: https://www.nuget.org/
- microsoft-edit: website set from the manifest: https://github.com/microsoft/edit
- microsoft-wingetcreate: website set from the manifest: https://github.com/microsoft/winget-create
- dbeaver-dbeaver-community: website set from the manifest: https://dbeaver.io/download/
- heidisql-heidisql: website set from the manifest: https://www.heidisql.com/
- dbbrowserforsqlite-dbbrowserforsqlite: website set from the manifest: https://sqlitebrowser.org/dl/
- mongodb-compass-full: website set from the manifest: https://www.mongodb.com/products/compass
- mongodb-shell: website set from the manifest: https://www.mongodb.com/products/shell
- mongodb-server: website set from the manifest: https://www.mongodb.com/try/download/community
- postgresql-postgresql-17: website set from the manifest: https://www.postgresql.org/download/windows/
- postgresql-postgresql-16: website set from the manifest: https://www.postgresql.org/download/windows/
- postgresql-pgadmin: website set from the manifest: https://www.pgadmin.org/download/pgadmin-4-windows/
- oracle-mysql: website set from the manifest: https://www.oracle.com/
- mariadb-server: website set from the manifest: https://mariadb.org/download/
- microsoft-sqlserver-2022-express: website set from the manifest: https://www.microsoft.com/en-us/
- tortoisegit-tortoisegit: website set from the manifest: https://tortoisegit.org/
- tortoisesvn-tortoisesvn: website set from the manifest: https://tortoisesvn.net/downloads.html
- gitextensionsteam-gitextensions: website set from the manifest: https://gitextensions.github.io/
- axosoft-gitkraken: website set from the manifest: https://www.gitkraken.com/git-client
- atlassian-sourcetree: website set from the manifest: https://www.sourcetreeapp.com/
- mercurial-mercurial: website set from the manifest: https://www.mercurial-scm.org/
- winmerge-winmerge: website set from the manifest: https://winmerge.org/
- kde-kdiff3: website set from the manifest: https://apps.kde.org/kdiff3/
- apache-netbeans: website set from the manifest: https://netbeans.apache.org/
- anaconda-anaconda3: website set from the manifest: https://www.anaconda.com/download
- anaconda-miniconda3: website set from the manifest: https://docs.anaconda.com/free/miniconda/
- posit-rstudio: website set from the manifest: https://posit.co/products/open-source/rstudio/
- rproject-r: website set from the manifest: https://cloud.r-project.org/
- unity-unityhub: website set from the manifest: https://unity.com/unity-hub
- godotengine-godotengine: website set from the manifest: https://godotengine.org/download/windows
- vscodium-vscodium: website set from the manifest: https://vscodium.com/
- anysphere-cursor: website set from the manifest: https://www.cursor.com/
- zedindustries-zed: website set from the manifest: https://zed.dev/windows
- lapce-lapce: website set from the manifest: https://lapce.dev/
- kde-kate: website set from the manifest: https://kate-editor.org/
- geany-geany: website set from the manifest: https://www.geany.org/
- rizonesoft-notepad3: website set from the manifest: https://www.rizonesoft.com/downloads/notepad3/
- zyedidia-micro: website set from the manifest: https://micro-editor.github.io/
- ollama-ollama: website set from the manifest: https://ollama.com/
- elementlabs-lmstudio: website set from the manifest: https://lmstudio.ai/
- wiresharkfoundation-wireshark: website set from the manifest: https://www.wireshark.org/
- insecure-nmap: website set from the manifest: https://nmap.org/
- telerik-fiddler-classic: website set from the manifest: https://www.telerik.com/fiddler/fiddler-classic
- portswigger-burpsuite-community: website set from the manifest: https://portswigger.net/burp/communitydownload
- zap-zap: website set from the manifest: https://github.com/zaproxy/zaproxy
- putty-putty: website set from the manifest: https://www.chiark.greenend.org.uk/~sgtatham/putty/
- winscp-winscp: website set from the manifest: https://winscp.net/
- mobatek-mobaxterm: website set from the manifest: https://mobaxterm.mobatek.net/
- termius-termius: website set from the manifest: https://termius.com/free-ssh-client-for-windows
- eugeny-tabby: website set from the manifest: https://tabby.sh/
- warp-warp: website set from the manifest: https://www.warp.dev/windows-terminal
- alacritty-alacritty: website set from the manifest: https://github.com/alacritty/alacritty
- wez-wezterm: website set from the manifest: https://wezterm.org/
- nushell-nushell: website set from the manifest: https://github.com/nushell/integrations
- starship-starship: website set from the manifest: https://starship.rs/
- jandedobbeleer-ohmyposh: website set from the manifest: https://ohmyposh.dev/
- junegunn-fzf: website set from the manifest: https://github.com/junegunn/fzf
- burntsushi-ripgrep-msvc: website set from the manifest: https://github.com/BurntSushi/ripgrep
- sharkdp-fd: website set from the manifest: https://github.com/sharkdp/fd
- sharkdp-bat: website set from the manifest: https://github.com/sharkdp/bat
- eza-community-eza: website set from the manifest: https://github.com/eza-community/eza
- ajeetdsouza-zoxide: website set from the manifest: https://github.com/ajeetdsouza/zoxide
- dandavison-delta: website set from the manifest: https://github.com/dandavison/delta
- jqlang-jq: website set from the manifest: https://github.com/jqlang/jq
- mikefarah-yq: website set from the manifest: https://mikefarah.gitbook.io/yq
- curl-curl: website set from the manifest: https://curl.se/
- jernejsimoncic-wget: website set from the manifest: https://eternallybored.org/misc/wget/
- gnupg-gpg4win: website set from the manifest: https://www.gpg4win.org/
- gerardog-gsudo: website set from the manifest: https://gerardog.github.io/gsudo/
- casey-just: website set from the manifest: https://github.com/casey/just
- task-task: website set from the manifest: https://taskfile.dev/
- zig-zig: website set from the manifest: https://ziglang.org/
- shininglight-openssl-light: website set from the manifest: https://slproweb.com/products/Win32OpenSSL.html
- chocolatey-chocolatey: website set from the manifest: https://github.com/chocolatey/choco
- coreybutler-nvmforwindows: website set from the manifest: https://github.com/coreybutler/nvm-windows
- schniz-fnm: website set from the manifest: https://github.com/Schniz/fnm
- volta-volta: website set from the manifest: https://volta.sh/
- lengockhoa-laragon: website set from the manifest: https://laragon.org/
- teratermproject-teraterm: website set from the manifest: https://teratermproject.github.io/index-en.html
- genymobile-scrcpy: website set from the manifest: https://github.com/Genymobile/scrcpy
- google-platformtools: website set from the manifest: https://developer.android.com/tools/releases/platform-tools
- microsoft-sysinternals-processexplorer: website set from the manifest: https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer
- microsoft-sysinternals-processmonitor: website set from the manifest: https://learn.microsoft.com/en-us/sysinternals/downloads/procmon
- microsoft-sysinternals-autoruns: website set from the manifest: https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns
- winsiderss-systeminformer: website set from the manifest: https://system-informer.com/
- x64dbg-x64dbg: website set from the manifest: https://github.com/x64dbg/x64dbg
- dnspyex-dnspy: website set from the manifest: https://github.com/dnSpyEx/dnSpy
- icsharpcode-ilspy: website set from the manifest: https://github.com/icsharpcode/ILSpy
- mhnexus-hxd: website set from the manifest: https://mh-nexus.de/en/hxd/
- werwolv-imhex: website set from the manifest: https://github.com/WerWolv/ImHex
- angusjohnson-resourcehacker: website set from the manifest: https://www.angusj.com/resourcehacker/
- microsoft-vcredist-2015plus-x64: website set from the manifest: https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist
- microsoft-vcredist-2015plus-x86: website set from the manifest: https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist
- microsoft-edgewebview2runtime: website set from the manifest: https://developer.microsoft.com/microsoft-edge/webview2/
- microsoft-vcredist-2013-x64: website set from the manifest: https://support.microsoft.com/en-us/help/4032938/update-for-visual-c-2013-redistributable-package
- python-python-3-13: website set from the manifest: https://www.python.org/
- python-python-3-12: website set from the manifest: https://www.python.org/
- python-python-3-11: website set from the manifest: https://www.python.org/
- python-python-3-10: website set from the manifest: https://www.python.org/
- microsoft-visualstudiocode-insiders: website set from the manifest: https://code.visualstudio.com/
- kicad-kicad: website set from the manifest: https://www.kicad.org/download/windows/
- raspberrypifoundation-raspberrypiimager: website set from the manifest: https://github.com/raspberrypi/rpi-imager/
- winfsp-winfsp: website set from the manifest: https://winfsp.dev/
- plex-plex: website set from the manifest: https://www.plex.tv/
- plex-plexamp: website set from the manifest: https://www.plex.tv/plexamp/
- plex-plexmediaserver: website set from the manifest: https://www.plex.tv/
- jellyfin-server: website set from the manifest: https://jellyfin.org/
- xbmcfoundation-kodi: website set from the manifest: https://kodi.tv/download/windows/
- apple-itunes: website set from the manifest: https://www.apple.com/itunes/
- deezer-deezer: website set from the manifest: https://www.deezer.com/explore/download/
- aimp-aimp: website set from the manifest: https://www.aimp.ru/
- peterpawlowski-foobar2000: website set from the manifest: https://www.foobar2000.org/
- daum-potplayer: website set from the manifest: https://potplayer.tv/
- clsid2-mpc-hc: website set from the manifest: https://github.com/clsid2/mpc-hc
- smplayer-smplayer: website set from the manifest: https://www.smplayer.info/
- meltytech-shotcut: website set from the manifest: https://shotcut.org/
- kde-kdenlive: website set from the manifest: https://kdenlive.org/
- openshot-openshot: website set from the manifest: https://www.openshot.org/download/
- gyan-ffmpeg: website set from the manifest: https://www.gyan.dev/ffmpeg/builds/
- yt-dlp-yt-dlp: website set from the manifest: https://github.com/yt-dlp/yt-dlp
- moritzbunkus-mkvtoolnix: website set from the manifest: https://mkvtoolnix.download/
- mediaarea-mediainfo-gui: website set from the manifest: https://mediaarea.net/MediaInfo
- oliveteam-olivevideoeditor: website set from the manifest: https://olivevideoeditor.org/
- lmms-lmms: website set from the manifest: https://lmms.io/download
- musescore-musescore: website set from the manifest: https://musescore.org/en
- florianheidenreich-mp3tag: website set from the manifest: https://www.mp3tag.de/en/
- musicbrainz-picard: website set from the manifest: https://picard.musicbrainz.org/
- elgato-streamdeck: website set from the manifest: https://www.elgato.com/s/downloads
- nickemanarin-screentogif: website set from the manifest: https://www.screentogif.com/
- flameshot-flameshot: website set from the manifest: https://flameshot.org/
- greenshot-greenshot: website set from the manifest: https://getgreenshot.org/
- skillbrains-lightshot: website set from the manifest: https://app.prntscr.com/en
- irfanskiljan-irfanview: website set from the manifest: https://www.irfanview.com/
- xnsoft-xnviewmp: website set from the manifest: https://www.xnview.com/en/xnviewmp/
- xnsoft-xnconvert: website set from the manifest: https://www.xnview.com/en/xnconvert/
- duongdieuphap-imageglass: website set from the manifest: https://imageglass.org/
- bandisoft-honeyview: website set from the manifest: https://en.bandisoft.com/honeyview
- jurplel-qview: website set from the manifest: https://interversehq.com/qview
- nikse-subtitleedit: website set from the manifest: https://github.com/SubtitleEdit/subtitleedit
- lightninguk-imgburn: website set from the manifest: https://www.imgburn.com/index.php?act=download
- guinpinsoft-makemkv: website set from the manifest: https://www.makemkv.com/
- upscayl-upscayl: website set from the manifest: https://upscayl.org/download
- randomengy-vidcoder: website set from the manifest: https://vidcoder.net/
- bytedance-capcut: website set from the manifest: https://www.capcut.com/
- streamlink-streamlink: website set from the manifest: https://streamlink.github.io/
- stremio-stremio: website set from the manifest: https://www.stremio.com/
- openmedia-4kvideodownloader: website set from the manifest: https://www.4kdownload.com/-cunpg/video-downloader
- calibre-calibre: website set from the manifest: https://calibre-ebook.com/
- amazon-kindle: website set from the manifest: https://www.amazon.com/gp/browse.html?node=16571048011
- digitalscholar-zotero: website set from the manifest: https://www.zotero.org/
- moonlightgamestreamingproject-moonlight: website set from the manifest: https://moonlight-stream.org/
- lizardbyte-sunshine: website set from the manifest: https://github.com/LizardByte/Sunshine
- gimp-gimp-3: website set from the manifest: https://www.gimp.org/downloads/
- figma-figma: website set from the manifest: https://www.figma.com/downloads/
- synfig-synfigstudio: website set from the manifest: https://github.com/synfig/synfig
- scribus-scribus: website set from the manifest: https://www.scribus.net/
- freecad-freecad: website set from the manifest: https://www.freecad.org/downloads.php
- librecad-librecad: website set from the manifest: https://librecad.org/
- openscad-openscad: website set from the manifest: https://openscad.org/
- ultimaker-cura: website set from the manifest: https://ultimaker.com/software/ultimaker-cura
- prusa3d-prusaslicer: website set from the manifest: https://www.prusa3d.com/prusaslicer/
- softfever-orcaslicer: website set from the manifest: https://orcaslicer.com/
- bambulab-bambustudio: website set from the manifest: https://github.com/bambulab/BambuStudio
- jgraph-draw: website set from the manifest: https://github.com/jgraph/drawio-desktop
- xmind-xmind: website set from the manifest: https://xmind.app/
- imagemagick-imagemagick: website set from the manifest: https://imagemagick.org/
- darktable-darktable: website set from the manifest: https://www.darktable.org/
- blizzard-battlenet: website set from the manifest: https://download.battle.net/en-us/desktop
- electronicarts-eadesktop: website set from the manifest: https://www.ea.com/ea-app
- ubisoft-connect: website set from the manifest: https://ubisoftconnect.com/
- amazon-games: website set from the manifest: https://gaming.amazon.com/home
- itchio-itch: website set from the manifest: https://itch.io/app
- playnite-playnite: website set from the manifest: https://playnite.link/
- heroicgameslauncher-heroicgameslauncher: website set from the manifest: https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher
- prismlauncher-prismlauncher: website set from the manifest: https://github.com/PrismLauncher/PrismLauncher
- overwolf-curseforge: website set from the manifest: https://curseforge.overwolf.com/
- modrinth-modrinthapp: website set from the manifest: https://modrinth.com/app
- nexusmods-vortex: website set from the manifest: https://github.com/Nexus-Mods/Vortex
- libretro-retroarch: website set from the manifest: https://www.retroarch.com/?page=platforms
- pcsx2team-pcsx2: website set from the manifest: https://github.com/PCSX2/pcsx2
- ppssppteam-ppsspp: website set from the manifest: https://www.ppsspp.org/
- dolphinemulator-dolphin: website set from the manifest: https://dolphin-emu.org/
- scummvm-scummvm: website set from the manifest: https://www.scummvm.org/
- ppy-osu: website set from the manifest: https://osu.ppy.sh/
- guru3d-rtss: website set from the manifest: https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/
- logitech-ghub: website set from the manifest: https://support.logi.com/hc/en-us/articles/360025298133
- steelseries-gg: website set from the manifest: https://steelseries.com/gg
- nzxt-cam: website set from the manifest: https://www.nzxt.com/camapp
- rem0o-fancontrol: website set from the manifest: https://getfancontrol.com/
- wagnardsoft-displaydriveruninstaller: website set from the manifest: https://www.wagnardsoft.com/display-driver-uninstaller-ddu
- ocbase-occt-personal: website set from the manifest: https://www.ocbase.com/occt-personal-use
- parsec-parsec: website set from the manifest: https://parsec.app/
- logmein-hamachi: website set from the manifest: https://vpn.net/
- zerotier-zerotierone: website set from the manifest: https://www.zerotier.com/download
- bandisoft-bandizip: website set from the manifest: https://www.bandisoft.com/bandizip/
- giorgiotani-peazip: website set from the manifest: https://peazip.github.io/
- m2team-nanazip: website set from the manifest: https://github.com/M2Team/NanaZip
- rufus-rufus: website set from the manifest: https://rufus.ie/
- balena-etcher: website set from the manifest: https://etcher.balena.io/
- ventoy-ventoy: website set from the manifest: https://www.ventoy.net/
- bleachbit-bleachbit: website set from the manifest: https://www.bleachbit.org/
- revouninstaller-revouninstaller: website set from the manifest: https://www.revouninstaller.com/products/revo-uninstaller-free/
- klocman-bulkcrapuninstaller: website set from the manifest: https://www.bcuninstaller.com/
- antibodysoftware-wiztree: website set from the manifest: https://diskanalyzer.com/
- jamsoftware-treesize-free: website set from the manifest: https://www.jam-software.com/treesize_free
- windirstat-windirstat: website set from the manifest: https://github.com/windirstat/windirstat/releases/
- ditto-ditto: website set from the manifest: https://sabrogden.github.io/Ditto/
- hluk-copyq: website set from the manifest: https://github.com/hluk/CopyQ
- flow-launcher-flow-launcher: website set from the manifest: https://github.com/Flow-Launcher/Flow.Launcher
- bopsoft-listary: website set from the manifest: https://www.listary.com/
- filescommunity-files: website set from the manifest: https://github.com/files-community/Files
- ghisler-totalcommander: website set from the manifest: https://www.ghisler.com/
- dropbox-dropbox: website set from the manifest: https://www.dropbox.com/
- google-googledrive: website set from the manifest: https://workspace.google.com/products/drive/
- microsoft-onedrive: website set from the manifest: https://www.microsoft.com/microsoft-365/onedrive/download
- nextcloud-nextclouddesktop: website set from the manifest: https://nextcloud.com/
- mega-megasync: website set from the manifest: https://mega.nz/sync
- syncthing-syncthing: website set from the manifest: https://github.com/syncthing/syncthing
- germancoding-synctrayzor: website set from the manifest: https://github.com/GermanCoding/SyncTrayzor
- proton-protondrive: website set from the manifest: https://proton.me/drive
- rclone-rclone: website set from the manifest: https://rclone.org/
- restic-restic: website set from the manifest: https://github.com/restic/restic
- kopia-kopiaui: website set from the manifest: https://github.com/kopia/kopia
- cryptomator-cryptomator: website set from the manifest: https://cryptomator.org/
- idrix-veracrypt: website set from the manifest: https://veracrypt.io/
- bitwarden-bitwarden: website set from the manifest: https://bitwarden.com/
- keepassxcteam-keepassxc: website set from the manifest: https://keepassxc.org/
- dominikreichl-keepass: website set from the manifest: https://keepass.info/
- proton-protonpass: website set from the manifest: https://proton.me/pass
- yubico-authenticator: website set from the manifest: https://www.yubico.com/products/yubico-authenticator/
- yubico-yubikeymanager: website set from the manifest: https://www.yubico.com/products/services-software/download/yubikey-manager/
- malwarebytes-malwarebytes: website set from the manifest: https://www.malwarebytes.com/mwb-download
- adguard-adguard: website set from the manifest: https://adguard.com/adguard-windows/overview.html
- proton-protonvpn: website set from the manifest: https://protonvpn.com/
- expressvpn-expressvpn: website set from the manifest: https://www.expressvpn.com/
- mullvadvpn-mullvadvpn: website set from the manifest: https://mullvad.net/
- wireguard-wireguard: website set from the manifest: https://www.wireguard.com/install/
- openvpntechnologies-openvpn: website set from the manifest: https://openvpn.net/community/
- openvpntechnologies-openvpnconnect: website set from the manifest: https://openvpn.net/client/
- windscribe-windscribe: website set from the manifest: https://windscribe.com/
- surfshark-surfshark: website set from the manifest: https://surfshark.com/
- ivpn-ivpn: website set from the manifest: https://www.ivpn.net/apps-windows/
- cloudflare-warp: website set from the manifest: https://one.one.one.one/
- tailscale-tailscale: website set from the manifest: https://tailscale.com/download
- henryplusplus-simplewall: website set from the manifest: https://github.com/henrypp/simplewall/releases/tag/v.3.8.7
- oo-software-shutup10: website set from the manifest: https://www.oo-software.com/en/shutup10
- piriform-speccy: website set from the manifest: https://www.ccleaner.com/speccy
- cpuid-cpu-z: website set from the manifest: https://www.cpuid.com/softwares/cpu-z.html
- cpuid-hwmonitor: website set from the manifest: https://www.cpuid.com/softwares/hwmonitor.html
- realix-hwinfo: website set from the manifest: https://www.hwinfo.com/download/
- techpowerup-gpu-z: website set from the manifest: https://www.techpowerup.com/gpuz/
- alcpu-coretemp: website set from the manifest: https://www.alcpu.com/CoreTemp/
- crystaldewworld-crystaldiskinfo: website set from the manifest: https://crystalmark.info/en/software/crystaldiskinfo/
- crystaldewworld-crystaldiskmark: website set from the manifest: https://crystalmark.info/en/software/crystaldiskmark/
- librehardwaremonitor-librehardwaremonitor: website set from the manifest: https://github.com/LibreHardwareMonitor/LibreHardwareMonitor
- teamviewer-teamviewer: website set from the manifest: https://www.teamviewer.com/en/download/windows/
- glavsoft-tightvnc: website set from the manifest: https://www.tightvnc.com/
- realvnc-vncviewer: website set from the manifest: https://www.realvnc.com/connect/download/viewer/
- microsoft-remotedesktopclient: website set from the manifest: https://learn.microsoft.com/azure/virtual-desktop/users/connect-windows
- mremoteng-mremoteng: website set from the manifest: https://mremoteng.org/download
- notion-notion: website set from the manifest: https://www.notion.com/
- obsidian-obsidian: website set from the manifest: https://obsidian.md/
- joplin-joplin: website set from the manifest: https://joplinapp.org/
- logseq-logseq: website set from the manifest: https://logseq.com/
- evernote-evernote: website set from the manifest: https://evernote.com/download
- automattic-simplenote: website set from the manifest: https://simplenote.com/
- standardnotes-standardnotes: website set from the manifest: https://standardnotes.com/
- doist-todoist: website set from the manifest: https://todoist.com/
- appest-ticktick: website set from the manifest: https://www.ticktick.com/
- anki-anki: website set from the manifest: https://apps.ankiweb.net/
- zettlr-zettlr: website set from the manifest: https://www.zettlr.com/
- thedocumentfoundation-libreoffice: website set from the manifest: https://www.libreoffice.org/
- onlyoffice-desktopeditors: website set from the manifest: https://www.onlyoffice.com/en/desktop.aspx
- apache-openoffice: website set from the manifest: https://www.openoffice.org/
- sumatrapdf-sumatrapdf: website set from the manifest: https://github.com/sumatrapdfreader/sumatrapdf
- foxit-foxitreader: website set from the manifest: https://www.foxitsoftware.com/pdf-reader/
- kde-okular: website set from the manifest: https://okular.kde.org/
- geeksoftwaregmbh-pdf24creator: website set from the manifest: https://www.pdf24.org/en/
- ub-mannheim-tesseractocr: website set from the manifest: https://github.com/UB-Mannheim/tesseract/wiki
- josephfinney-text-grab: website set from the manifest: https://github.com/TheJoeFin/Text-Grab
- google-earthpro: website set from the manifest: https://www.google.com/earth/about/
- stellarium-stellarium: website set from the manifest: https://stellarium.org/
- microsoft-powerbi: website set from the manifest: https://www.microsoft.com/power-platform/products/power-bi/
- softdeluxe-freedownloadmanager: website set from the manifest: https://www.freedownloadmanager.org/download.htm
- appwork-jdownloader: website set from the manifest: https://jdownloader.org/
- qbittorrent-qbittorrent: website set from the manifest: https://www.qbittorrent.org/
- transmission-transmission: website set from the manifest: https://transmissionbt.com/
- delugeteam-deluge: website set from the manifest: https://deluge-torrent.org/
- agalwood-motrix: website set from the manifest: https://motrix.app/
- aria2-aria2: website set from the manifest: https://aria2.github.io/
- famatech-advancedipscanner: website set from the manifest: https://www.advanced-ip-scanner.com/
- angryziber-angryipscanner: website set from the manifest: https://angryip.org/
- rainmeter-rainmeter: website set from the manifest: https://www.rainmeter.net/
- rocksdanister-livelywallpaper: website set from the manifest: https://github.com/rocksdanister/lively
- flux-flux: website set from the manifest: https://justgetflux.com/
- xanderfrangos-twinkletray: website set from the manifest: https://github.com/xanderfrangos/twinkle-tray
- emoacht-monitorian: website set from the manifest: https://github.com/emoacht/Monitorian
- open-shell-open-shell-menu: website set from the manifest: https://open-shell.github.io/Open-Shell-Menu/
- file-new-project-eartrumpet: website set from the manifest: https://eartrumpet.app/
- randyrants-sharpkeys: website set from the manifest: https://www.randyrants.com/sharpkeys
- kde-kdeconnect: website set from the manifest: https://kdeconnect.kde.org/
- localsend-localsend: website set from the manifest: https://localsend.org/
- adrienallard-fileconverter: website set from the manifest: https://file-converter.io/
- nilesoft-shell: website set from the manifest: https://nilesoft.org/
- piriform-recuva: website set from the manifest: https://www.ccleaner.com/recuva
- cgsecurity-testdisk: website set from the manifest: https://www.cgsecurity.org/wiki/TestDisk
- dell-commandupdate: website set from the manifest: https://www.dell.com/
- logitech-optionsplus: website set from the manifest: https://www.logitech.com/software/logi-options-plus
- microsoft-windowsterminal-preview: website set from the manifest: https://github.com/microsoft/terminal
- microsoft-powershell-preview: website set from the manifest: https://microsoft.com/PowerShell
- grammarly-grammarly: website set from the manifest: https://www.grammarly.com/desktop/windows

</details>

## Published before, missing now

- ngrok-ngrok
- codeium-windsurf

## Warnings

None.
