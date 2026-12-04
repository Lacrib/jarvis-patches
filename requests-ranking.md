# Community request ranking

Every open request mirrored from
[morphe-patches.software](https://morphe-patches.software/requests), highest votes
first. `.github/workflows/requests-sync.yml` regenerates this file on every board update,
and `.github/workflows/ai-patch-queue.yml` starts the AI patch agent for the
highest-voted request that has not run yet. A request is marked `ran` as soon as a run is
approved for it, so an app runs once even when it loses votes afterwards: the queue skips
it and moves down the list, and it starts nothing while an agent run is active.

<!-- AI_PATCH_RANKING_START -->
| # | App | Package | Votes | Issue | AI patch |
|---|---|---|---|---|---|
| 1 | AdGuard VPN — private proxy | `com.adguard.vpn` | 381 | #646 | — |
| 2 | Shizuku | `moe.shizuku.privileged.api` | 327 | #197 | — |
| 3 | Spotify | `com.spotify.music` | 285 | #566 | — |
| 4 | 8 Ball Pool | `com.miniclip.eightballpool` | 246 | #482 | — |
| 5 | Obsidian | `md.obsidian` | 243 | #183 | — |
| 6 | Balatro | `com.playstack.balatro.android` | 235 | #570 | — |
| 7 | VPhoneOS: Android Emulator | `com.yoyo.snake.rush` | 219 | #563 | — |
| 8 | DeepL Translate | `com.deepl.mobiletranslator` | 214 | #387 | — |
| 9 | FL Studio Mobile | `com.imageline.FLM` | 212 | #568 | — |
| 10 | Geometry Dash | `com.robtopx.geometryjump` | 193 | #551 | — |
| 11 | Instagram Lite | `com.instagram.lite` | 192 | #436 | — |
| 12 | MediaFire | `com.mediafire.android` | 175 | #389 | — |
| 13 | Steam | `com.valvesoftware.android.steam.community` | 172 | #283 | — |
| 14 | Glassify: Widgets & Themes | `com.mahmoudzadah.glassifywidgets` | 166 | #600 | — |
| 15 | App Cloner Premium & Add-ons | `com.applisto.appcloner.premium` | 160 | #487 | — |
| 16 | Google Drive | `com.google.android.apps.docs` | 157 | #273 | — |
| 17 | TP-Link Tapo | `com.tplink.iot` | 152 | #620 | — |
| 18 | KWGT Kustom Widget Pro Key | `org.kustom.widget.pro` | 150 | #525 | — |
| 19 | Signal Private Messenger | `org.thoughtcrime.securesms` | 149 | #379 | — |
| 20 | SimpleLogin \| Anti-spam | `io.simplelogin.android` | 146 | #413 | — |
| 21 | LocalSend: Transfer Files | `org.localsend.localsend_app` | 139 | #262 | — |
| 22 | Grammarly-AI Writing Assistant | `com.grammarly.android.keyboard` | 135 | #427 | — |
| 23 | Call of Duty®: Mobile | `com.activision.callofduty.shooter` | 134 | #560 | — |
| 24 | DSeek - Your AI Assistant | `com.deepseek.chat.nov` | 134 | #274 | — |
| 25 | Temp Mail - Temporary Email | `com.tempmail` | 133 | #352 | — |
| 26 | Google Translate | `com.google.android.apps.translate` | 130 | #337 | — |
| 27 | Thunderbird: Free Your Inbox | `net.thunderbird.android` | 128 | #440 | — |
| 28 | Soul Knight | `com.ChillyRoom.DungeonShooter` | 126 | #490 | — |
| 29 | Blinkit: Groceries & more | `com.grofers.customerapp` | 124 | #630 | — |
| 30 | Cryptomator: Protect Privacy | `org.cryptomator.freemium` | 123 | #544 | — |
| 31 | BitLife - Life Simulator | `com.candywriter.bitlife` | 119 | #512 | — |
| 32 | Google Lens | `com.google.ar.lens` | 119 | #248 | — |
| 33 | Grindr - Gay Dating & Chat | `com.grindrapp.android` | 116 | #588 | — |
| 34 | Swiggy: Food Instamart Dineout | `in.swiggy.android` | 115 | #631 | — |
| 35 | Temu: Shop Like a Billionaire | `com.einnovation.temu` | 113 | #574 | — |
| 36 | Microsoft Copilot | `com.microsoft.office.officehubrow` | 112 | #355 | — |
| 37 | Snapseed | `com.niksoftware.snapseed` | 109 | #299 | — |
| 38 | Subway Surfers City | `com.sybogames.subway.surfers.game` | 102 | #402 | — |
| 39 | AdGuard Mail & Temp Mail | `com.adguard.email` | 99 | #613 | — |
| 40 | Files by Google | `com.google.android.apps.nbu.files` | 97 | #360 | — |
| 41 | AnyDesk Remote Desktop | `com.anydesk.anydeskandroid` | 96 | #439 | — |
| 42 | YouTube Studio | `com.google.android.apps.youtube.creator` | 93 | #391 | — |
| 43 | Dead Cells | `com.playdigious.deadcells.mobile` | 92 | #435 | — |
| 44 | Microsoft PowerPoint | `com.microsoft.office.powerpoint` | 92 | #519 | — |
| 45 | bilibili - Anime · Video HD | `com.bilibili.app.in` | 89 | #397 | — |
| 46 | Character AI: Chat, Talk, Text | `ai.character.app` | 85 | #507 | — |
| 47 | Notion: AI Workspace | `notion.id` | 85 | #290 | — |
| 48 | Lemur Browser: Web Extensions | `com.lemurbrowser.exts` | 82 | #626 | — |
| 49 | Google Assistant | `com.google.android.apps.googleassistant` | 80 | #233 | — |
| 50 | Google Opinion Rewards | `com.google.android.apps.paidtasks` | 79 | #241 | — |
| 51 | Readest: EPUB & PDF Reader | `com.bilingify.readest` | 78 | #412 | — |
| 52 | Bike Indoor, Corrida, Pilates | `com.weflowoficial.weflowapp` | 77 | #315 | — |
| 53 | TuneIn Radio: Music & Sports | `tunein.player` | 77 | #455 | — |
| 54 | USB Audio Player PRO | `com.extreamsd.usbaudioplayerpro` | 77 | #491 | — |
| 55 | ElevenReader: Read Books Aloud | `io.elevenlabs.readerapp` | 74 | #576 | — |
| 56 | Google Keep - Notes and lists | `com.google.android.keep` | 74 | #272 | — |
| 57 | Wallpaper Engine | `io.wallpaperengine.weclient` | 74 | #185 | — |
| 58 | WorldBox - Sandbox God Sim | `com.mkarpenko.worldbox` | 74 | #479 | — |
| 59 | Zomato: Food Delivery & Dining | `com.application.zomato` | 74 | #628 | — |
| 60 | PDLUP - Padel Matchmaker | `com.pdlup.app` | 73 | #545 | — |
| 61 | Virtual Master - Android Clone | `com.clone.android.dual.space` | 73 | #189 | — |
| 62 | VSCodroid: Code Editor & IDE | `com.vscodroid` | 73 | #495 | — |
| 63 | Japanese Kanji Study - 漢字学習 | `com.mindtwisted.kanjistudy` | 70 | #587 | — |
| 64 | Udemy - Online Courses | `com.udemy.android` | 70 | #168 | — |
| 65 | Aloha Browser - Private VPN | `com.aloha.browser` | 69 | #619 | — |
| 66 | Macrorify - Image Auto Clicker | `com.kok_emm.mobile` | 69 | #577 | — |
| 67 | Google Docs | `com.google.android.apps.docs.editors.docs` | 68 | #252 | — |
| 68 | Wallpapers | `com.google.android.apps.wallpaper` | 67 | #416 | — |
| 69 | Uber: Rides, eats, hotels | `com.ubercab` | 66 | #346 | — |
| 70 | JioSaavn - Music & Podcasts | `com.jio.media.jiobeats` | 65 | #608 | — |
| 71 | WhatsApp | `com.whatsapp` | 65 | #500 | — |
| 72 | Brawl Stars | `com.supercell.brawlstars` | 64 | #425 | — |
| 73 | Yahoo Mail: Your Email & Inbox | `com.yahoo.mobile.client.android.mail` | 63 | #597 | — |
| 74 | Ludo King® | `com.ludo.king` | 62 | #377 | — |
| 75 | Google Meet | `com.google.android.apps.tachyon` | 61 | #596 | — |
| 76 | Photoroom: AI Photo & Video | `com.photoroom.app` | 61 | #539 | — |
| 77 | ELSA Speak: English Learning | `us.nobarriers.elsa` | 58 | #481 | — |
| 78 | Getcontact | `app.source.getcontact` | 58 | #634 | — |
| 79 | TDM: Files Download Manager | `com.tdm.manager` | 57 | #582 | — |
| 80 | addy.io | `host.stjin.anonaddy` | 55 | #323 | — |
| 81 | eFootBase: DB & Community | `com.wildpluto.efbase` | 55 | #592 | — |
| 82 | Nextcloud | `com.nextcloud.client` | 55 | #472 | — |
| 83 | PREQUEL: Photo Editor, Filters | `com.prequel.app` | 55 | #599 | — |
| 84 | Shopee MY: No Shipping Fee | `com.shopee.my` | 55 | #611 | — |
| 85 | GeForce NOW Cloud Gaming | `com.nvidia.geforcenow` | 54 | #162 | — |
| 86 | Stumble Guys | `com.kitkagames.fallbuddies` | 54 | #367 | — |
| 87 | Zepto: Groceries in minutes | `com.zeptoconsumerapp` | 54 | #629 | — |
| 88 | Enter the Gungeon DEMO | `com.devolverdigital.enterthegungeon` | 53 | #593 | — |
| 89 | Gallery | `com.google.android.apps.photosgo` | 53 | #235 | — |
| 90 | Google Earth | `com.google.earth` | 53 | #245 | — |
| 91 | Mobolist: Phone Prices & Specs | `com.mobolist` | 53 | #586 | — |
| 92 | Notewise - AI Notes, PDF, Docs | `com.yygg.note.app` | 53 | #538 | — |
| 93 | Automatic Tag Editor | `com.fillobotto.mp3tagger` | 52 | #372 | — |
| 94 | Web Video Cast \| Browser to TV | `com.instantbits.cast.webvideo` | 52 | #314 | — |
| 95 | Piano Tiles 2™ - Piano Game | `com.kooapps.pianotiles2gp` | 51 | #514 | — |
| 96 | BALL x PIT | `com.devolverdigital.ballxpit` | 50 | #522 | — |
| 97 | Kagi | `com.kagi.search` | 50 | #322 | — |
| 98 | Xiaomi Home | `com.xiaomi.smarthome` | 50 | #380 | — |
| 99 | Coursera: Grow your career | `org.coursera.android` | 49 | #176 | — |
| 100 | Quillbot: AI Writing Assistant | `com.quillbot.mobile` | 48 | #591 | — |
| 101 | Google Home | `com.google.android.apps.chromecast.app` | 47 | #286 | — |
| 102 | Alien: Isolation | `com.feralinteractive.alienisolation_android` | 46 | #524 | — |
| 103 | Bumble For Friends: Meet IRL | `com.bumblebff.app` | 46 | #210 | — |
| 104 | The Catapult 2 : bone masters | `com.byv.TheCatapult2` | 46 | #142 | — |
| 105 | Vinted: Shop & sell pre-loved | `fr.vinted` | 46 | #426 | — |
| 106 | Google Tasks | `com.google.android.apps.tasks` | 45 | #243 | — |
| 107 | Oxford Dictionary & Thesaurus | `com.mobisystems.msdict.embedded.wireless.oxford.dictionaryofenglish` | 45 | #502 | — |
| 108 | PW - India's Learning Platform | `xyz.penpencil.physicswala` | 45 | #433 | — |
| 109 | Anker soundcore | `com.oceanwing.soundcore` | 44 | #430 | — |
| 110 | Steam Chat | `com.valvesoftware.android.steam.friendsui` | 44 | #285 | — |
| 111 | Steam Link | `com.valvesoftware.steamlink` | 44 | #284 | — |
| 112 | MCPEDL for Minecraft | `com.overwolf.mcpedl` | 43 | #506 | — |
| 113 | YPT - Study Timer & Tracker | `com.pallo.passiontimerscoped` | 43 | #635 | — |
| 114 | Evo Pop | `com.zeptolab.evopop` | 42 | #110 | — |
| 115 | Google Cloud | `com.google.android.apps.cloudconsole` | 42 | #232 | — |
| 116 | Netflix | `com.netflix.mediaclient` | 42 | #396 | — |
| 117 | AppBlock - Block Apps & Sites | `cz.mobilesoft.appblock` | 41 | #386 | — |
| 118 | KMPlayer - All Video Player | `com.kmplayer` | 41 | #615 | — |
| 119 | Simkl Lists: TV, Anime, Movies | `com.simkl.lists` | 41 | #567 | — |
| 120 | SpyFall: Who is the Spy? | `io.github.maxcriser.spyfall` | 41 | #513 | — |
| 121 | Calculator | `com.google.android.calculator` | 40 | #234 | — |
| 122 | Qobuz: Music & Editorial | `com.qobuz.music` | 40 | #419 | — |
| 123 | Blitzer.de PRO | `de.blitzer.plus` | 39 | #465 | — |
| 124 | Migii JLPT: JLPT test N5-N1 | `com.eup.mytest` | 39 | #499 | — |
| 125 | Nawgati: Fuel, CNG, EV & More | `in.cng.ecoconnect` | 39 | #353 | — |
| 126 | Wear OS by Google Smartwatch | `com.google.android.wearable.app` | 39 | #155 | — |
| 127 | Amazon Kindle: Reading App | `com.amazon.kindle` | 38 | #220 | — |
| 128 | Google’s Find Hub | `com.google.android.apps.adm` | 38 | #251 | — |
| 129 | Instant Mail - disposable mail | `com.temporary.email.pro` | 38 | #643 | — |
| 130 | PikPak-Safe Cloud, Video Saver | `com.pikcloud.pikpak` | 38 | #624 | — |
| 131 | The Catapult | `com.byv.TheCatapult` | 38 | #141 | — |
| 132 | 魔法使いの夜 | `com.aniplex.mahoyo` | 38 | #293 | — |
| 133 | Grow Empire: Rome | `com.empire.grow.rome` | 37 | #143 | — |
| 134 | Slay the Spire | `com.humble.SlayTheSpire` | 37 | #569 | — |
| 135 | Google Sheets | `com.google.android.apps.docs.editors.sheets` | 36 | #250 | — |
| 136 | HoYoLAB | `com.mihoyo.hoyolab` | 36 | #316 | — |
| 137 | rednote | `com.xingin.xhs` | 36 | #378 | — |
| 138 | Scientific calculator plus 991 | `advanced.scientific.calculator.calc991.plus` | 36 | #384 | — |
| 139 | Babbel - Learn Languages | `com.babbel.mobile.android.en` | 35 | #589 | — |
| 140 | Clock | `com.google.android.deskclock` | 35 | #362 | — |
| 141 | Felicity Music Player (Trial) | `app.simple.felicity` | 35 | #627 | — |
| 142 | MovieBox | `com.community.oneroom` | 35 | #564 | — |
| 143 | Readle: Learn Languages Daily | `com.langster.languages` | 35 | #480 | — |
| 144 | Candy Crush Jelly Saga | `com.king.candycrushjellysaga` | 34 | #404 | — |
| 145 | Freenotes - Notes Taking & PDF | `ai.note.notepad.memo.journal.freenote` | 34 | #648 | — |
| 146 | Last.fm | `fm.last.android` | 34 | #308 | — |
| 147 | Tap To Translate Screen | `com.tap_to_translate.snap_translate` | 34 | #365 | — |
| 148 | Friday Night Funkin' | `me.funkin.fnf` | 33 | #559 | — |
| 149 | Gaia GPS: Offline Trail Maps | `com.trailbehind.android.gaiagps.pro` | 33 | #622 | — |
| 150 | Google Classroom | `com.google.android.apps.classroom` | 33 | #249 | — |
| 151 | stats.fm for Spotify | `dev.netlob.spotistats` | 33 | #167 | — |
| 152 | Drops: Language Learning Games | `com.languagedrops.drops.international` | 32 | #557 | — |
| 153 | Indeed Job Search | `com.indeed.android.jobsearch` | 32 | #206 | — |
| 154 | Slice & Dice | `com.com.tann.dice` | 32 | #503 | — |
| 155 | Zepp | `com.huami.watch.hmwatchmanager` | 32 | #458 | — |
| 156 | Arivihan:10th-12th Board, NEET | `arivihan.technologies.doubtbuzzter2` | 31 | #13 | — |
| 157 | Brain Out®: Can you pass it? | `com.mind.quiz.brain.out` | 31 | #547 | — |
| 158 | BuzzKill Notification Manager | `com.samruston.buzzkill` | 31 | #445 | — |
| 159 | Fabulous Daily Routine Planner | `co.thefabulous.app` | 31 | #175 | — |
| 160 | HelloTalk - Learn Languages | `com.hellotalk` | 31 | #409 | — |
| 161 | KLWP Live Wallpaper Maker | `org.kustom.wallpaper` | 31 | #342 | — |
| 162 | Locus Map Outdoor Navigation | `menion.android.locus` | 31 | #446 | — |
| 163 | RaiPlay | `it.rainet` | 31 | #459 | — |
| 164 | Redact: Delete Tweets & Posts | `dev.redact.app` | 31 | #431 | — |
| 165 | Windy.app - Enhanced forecast | `co.windyapp.android` | 31 | #610 | — |
| 166 | Aurora Store (gitlab version) | `com.aurora.store` | 30 | #68 | — |
| 167 | Beelinguapp Language Learning | `com.david.android.languageswitch` | 30 | #443 | — |
| 168 | com.pandavpn.androidproxy | `com.pandavpn.androidproxy` | 30 | #17 | — |
| 169 | OBDeleven – OBD2 car scanner | `com.voltasit.obdeleven.basic` | 30 | #555 | — |
| 170 | Sniper 3D：Gun Shooting Games | `com.fungames.sniper3d` | 30 | #301 | — |
| 171 | AOL: Email News Weather | `com.aol.mobile.aolapp` | 29 | #529 | — |
| 172 | ISS Detector Satellite Tracker | `com.runar.issdetector` | 29 | #406 | — |
| 173 | MAPS.ME: Offline maps GPS Nav | `com.mapswithme.maps.pro` | 29 | #349 | — |
| 174 | METROV Launcher | `com.tuzkituan.metrov` | 29 | #473 | — |
| 175 | Aloha Browser (Beta) | `com.alohamobile.browser` | 28 | #453 | — |
| 176 | Any.do - To do list & Calendar | `com.anydo` | 28 | #585 | — |
| 177 | Concepts: Sketch, Note, Draw | `com.tophatch.concepts` | 28 | #492 | — |
| 178 | Grab - Taxi & Food Delivery | `com.grabtaxi.passenger` | 28 | #350 | — |
| 179 | Spark Mail: AI Email, Calendar | `com.readdle.spark` | 28 | #418 | — |
| 180 | TheoTown: City Builder | `info.flowersoft.theotown.theotown` | 28 | #370 | — |
| 181 | Truecaller | `com.truecaller` | 28 | #369 | — |
| 182 | zFont 3 - Emoji & Font Changer | `com.htetznaing.zfont2` | 28 | #341 | — |
| 183 | Meta AI | `com.facebook.stella` | 27 | #109 | — |
| 184 | Mondly: Learn 41 Languages | `com.atistudios.mondly.languages` | 27 | #374 | — |
| 185 | Yomu Yomu: Read&Learn Japanese | `org.sinamon.yomuyomu` | 27 | #510 | — |
| 186 | YouTube Create: Video editor | `com.google.android.apps.youtube.producer` | 27 | #238 | — |
| 187 | CleverType AI Keyboard | `com.clevertype.ai.keyboard` | 26 | #520 | — |
| 188 | Google Chat | `com.google.android.apps.dynamite` | 26 | #239 | — |
| 189 | MiXplorer Silver File Manager | `com.mixplorer.silver` | 26 | #149 | — |
| 190 | MuseScore: Music Chords & Tabs | `com.musescore.playerlite` | 26 | #489 | — |
| 191 | pCloud: Cloud Storage | `com.pcloud.pcloud` | 26 | #302 | — |
| 192 | Samsung Smart Keyboard | `com.samsung.android.smartkeyboardmanager` | 26 | #221 | — |
| 193 | StoryGraph | `com.thestorygraph.thestorygraph` | 26 | #159 | — |
| 194 | Airbrush: Face & Photo Editor | `com.magicv.airbrush` | 25 | #537 | — |
| 195 | DailyArt - Daily Dose of Art | `com.moiseum.dailyart2` | 25 | #464 | — |
| 196 | Forum, a Facebook app | `com.facebook.ember` | 25 | #317 | — |
| 197 | Google Go | `com.google.android.apps.searchlite` | 25 | #236 | — |
| 198 | MemeOS Enhancer: for HyperOS | `en.hyperosdownloader` | 25 | #604 | — |
| 199 | Pano Scrobbler for LastFM | `com.arn.scrobble` | 25 | #579 | — |
| 200 | PW Books NCERT Books Solutions | `ai.ncert.physicswala` | 25 | #632 | — |
| 201 | Simply Piano: Learn Piano Fast | `com.joytunes.simplypiano` | 25 | #173 | — |
| 202 | Tarteel: AI Quran Memorization | `com.mmmoussa.iqra` | 25 | #644 | — |
| 203 | Vidio: Sports, Movies, Series | `com.vidio.android` | 25 | #527 | — |
| 204 | Asphalt Legends - Racing Game | `com.gameloft.android.ANMP.GloftA9HM` | 24 | #331 | — |
| 205 | ChatGPT | `com.openai.chatgpt` | 24 | #428 | — |
| 206 | Day R Survival: Last Survivor | `com.gm_shaber.dayr` | 24 | #300 | — |
| 207 | Google Slides | `com.google.android.apps.docs.editors.slides` | 24 | #244 | — |
| 208 | Health Connect | `com.google.android.apps.healthdata` | 24 | #246 | — |
| 209 | Shopee Indonesia | `com.shopee.id` | 24 | #505 | — |
| 210 | Tadoku: Learn Japanese Reading | `com.brilliantcorp.japanesetube` | 24 | #516 | — |
| 211 | 抖音 Douyin | `com.ss.android.ugc.aweme.mobile` | 24 | #34 | — |
| 212 | @Voice: Text to Speech Reader | `com.hyperionics.avar` | 23 | #469 | — |
| 213 | Bingers: TV & Movie Tracker | `app.bingers` | 23 | #636 | — |
| 214 | HITV - Drama, Movie, Series | `com.captha.didymoi` | 23 | #501 | — |
| 215 | ITVX | `air.ITVMobilePlayer` | 23 | #640 | — |
| 216 | Loklok：HD Movie&TV | `com.risa.umbra` | 23 | #486 | — |
| 217 | Nintendo Switch App | `com.nintendo.znca` | 23 | #184 | — |
| 218 | Notability: AI & PDF Notes | `com.gingerlabs.notability` | 23 | #254 | — |
| 219 | Piano Tiles ™ - Tap Music Game | `com.kooapps.pianotilesgp` | 23 | #515 | — |
| 220 | V380 Pro | `com.macrovideo.v380pro` | 23 | #488 | — |
| 221 | Vice 6 Companion | `com.vice6.companion` | 23 | #298 | — |
| 222 | Chai: Chat AI Platform | `com.Beauchamp.Messenger.external` | 22 | #511 | — |
| 223 | Cinexplore: TV & Movie Tracker | `com.fidloo.cinexplore` | 22 | #401 | — |
| 224 | FujiStyle - Film Recipes Frame | `com.fujistylelead.global` | 22 | #496 | — |
| 225 | Pixel Bookmarks | `com.psh.pixel_bookmarks` | 22 | #307 | — |
| 226 | Rdio Scanner | `solutions.saubeo.rdioScanner` | 22 | #122 | — |
| 227 | Simply Guitar - Learn Guitar | `com.joytunes.simplyguitar` | 22 | #174 | — |
| 228 | Starbucks | `com.starbucks.mobilecard` | 22 | #616 | — |
| 229 | dataDex - Pokédex for Pokémon | `com.talzz.datadex` | 21 | #606 | — |
| 230 | Fable: Track & Discuss Books | `co.fable.fable` | 21 | #203 | — |
| 231 | Flo Ovulation & Period Tracker | `org.iggymedia.periodtracker` | 21 | #508 | — |
| 232 | Kaufland - Shopping & Offers | `com.kaufland.Kaufland` | 21 | #383 | — |
| 233 | Mango Languages Learning | `com.mango.android` | 21 | #410 | — |
| 234 | NetShort - Popular Dramas & TV | `com.netshort.abroad` | 21 | #590 | — |
| 235 | OldRoll - Vintage Film Camera | `com.accordion.analogcam` | 21 | #602 | — |
| 236 | Plato: Fun Multiplayer Games | `com.plato.android` | 21 | #530 | — |
| 237 | Shopee: Mua Sắm Online | `com.shopee.vn` | 21 | #303 | — |
| 238 | Bookmory - reading tracker | `net.tonysoft.bookmory` | 20 | #485 | — |
| 239 | eFHUB™ 27 | `com.nova.peshub22` | 20 | #543 | — |
| 240 | Facetune: Photo & Video Editor | `com.lightricks.facetune.free` | 20 | #414 | — |
| 241 | My Boy! - GBA Emulator | `com.fastemulator.gba` | 20 | #146 | — |
| 242 | My OldBoy! - GBC Emulator | `com.fastemulator.gbc` | 20 | #147 | — |
| 243 | Notebloc Scanner - Scan to PDF | `com.notebloc.app` | 20 | #526 | — |
| 244 | Samsung Members | `com.samsung.android.voc` | 20 | #228 | — |
| 245 | Snapchat | `com.snapchat.android` | 20 | #128 | — |
| 246 | Trello: Daily Task Tracker | `com.trello` | 20 | #476 | — |
| 247 | Watch Manager | `com.samsung.wearable.watchuniteplugin` | 20 | #229 | — |
| 248 | Zero Cleaner: clear cache | `com.redsoft.zerocleaner` | 20 | #452 | — |
| 249 | EPIK - AI Photo & Video Editor | `com.snowcorp.epik` | 19 | #470 | — |
| 250 | Memento: Database & AI Apps | `com.luckydroid.droidbase` | 19 | #309 | — |
| 251 | Microsoft Translator | `com.microsoft.translator` | 19 | #188 | — |
| 252 | OLX: Compras Online e Vendas | `com.schibsted.bomnegocio.androidApp` | 19 | #466 | — |
| 253 | Samsung TV Plus - TV & Movies | `com.samsung.android.tvplus` | 19 | #225 | — |
| 254 | Twilio Authy Authenticator | `com.authy.authy` | 19 | #214 | — |
| 255 | UNiDAYS: Student Coupons | `com.myunidays` | 19 | #637 | — |
| 256 | Whoscall: Caller ID & Block | `gogolook.callgogolook2` | 19 | #451 | — |
| 257 | Widget Pro | `com.ayman.widget` | 19 | #598 | — |
| 258 | Alibaba.com - B2B marketplace | `com.alibaba.intl.android.apps.poseidon` | 18 | #164 | — |
| 259 | ExitLag: Fix Ping Mobile & Lag | `com.exitlag.gamebooster` | 18 | #546 | — |
| 260 | Google Family Link | `com.google.android.apps.kids.familylink` | 18 | #247 | — |
| 261 | Google Fit: Activity Tracking | `com.google.android.apps.fitness` | 18 | #237 | — |
| 262 | Kiwix | `org.kiwix.kiwixmobile` | 18 | #535 | — |
| 263 | Learn German with Seedlang | `com.seedlang.mobile.android.all` | 18 | #509 | — |
| 264 | Link to Windows | `com.microsoft.appmanager` | 18 | #125 | — |
| 265 | Microsoft Authenticator | `com.azure.authenticator` | 18 | #133 | — |
| 266 | mymind | `com.mymind.access` | 18 | #304 | — |
| 267 | Photo Editor - Collage Maker | `photocollage.photoeditor.collagemaker` | 18 | #368 | — |
| 268 | Preply: Language lessons | `com.preply` | 18 | #212 | — |
| 269 | Rosetta Stone Classic (2024) | `air.com.rosettastone.mobile.CoursePlayer` | 18 | #92 | — |
| 270 | TheNotch - Dynamic Island | `com.dattatech.thenotch` | 18 | #345 | — |
| 271 | Chord ai - learn any song | `com.chordai` | 17 | #456 | — |
| 272 | Cinopsys: Movie & TV Tracker | `com.cinopsys.movieshows` | 17 | #330 | — |
| 273 | Cooking Mama: Let's cook! | `jp.co.ofcr.cm00` | 17 | #450 | — |
| 274 | Galaxy Wearable | `com.samsung.android.app.watchmanager` | 17 | #260 | — |
| 275 | HiNative - Language Learning | `com.lang8.hinative` | 17 | #204 | — |
| 276 | IFTTT.ai: Automation made easy | `com.ifttt.ifttt` | 17 | #187 | — |
| 277 | italki: learn any language | `com.italki.app` | 17 | #270 | — |
| 278 | Period Calendar Period Tracker | `com.popularapp.periodcalendar` | 17 | #361 | — |
| 279 | Pizza Boy A: GBA Emulator | `it.dbtecno.pizzaboygba` | 17 | #398 | — |
| 280 | Carrion | `com.devolverdigital.carrion` | 16 | #497 | — |
| 281 | Cookie Clicker | `org.dashnet.cookieclicker` | 16 | #572 | — |
| 282 | Daily Mail: Breaking News | `com.dailymail.online` | 16 | #561 | — |
| 283 | Endel: Focus, Relax & Sleep | `com.endel.endel` | 16 | #434 | — |
| 284 | Falou - Fast language learning | `com.moymer.falou` | 16 | #80 | — |
| 285 | Galaxy Buds Pro Manager | `com.samsung.accessory.atticmgr` | 16 | #224 | — |
| 286 | Magic Eraser - AI Photo Editor | `com.duygiangdg.magiceraser` | 16 | #447 | — |
| 287 | Netto plus | `com.valuephone.vpnetto` | 16 | #373 | — |
| 288 | Radio Garden | `com.jonathanpuckey.radiogarden` | 16 | #160 | — |
| 289 | Remote Gamepad | `com.remotegamepad` | 16 | #594 | — |
| 290 | SteelSeries Arctis Companion | `com.steelseries.arctiscompanion` | 16 | #32 | — |
| 291 | Stimuler AI: English Fluency | `com.stimuler` | 16 | #478 | — |
| 292 | Whering:Digital Closet Stylist | `com.whering.app` | 16 | #483 | — |
| 293 | 红果短剧 - 好内容多品类随心看 | `com.phoenix.read.oversea.gp` | 16 | #99 | — |
| 294 | Cross Stitch: Color by Number | `com.inapp.cross.stitch` | 15 | #621 | — |
| 295 | Forest: Stay Focused | `cc.forestapp` | 15 | #295 | — |
| 296 | Garmin Connect™ | `com.garmin.android.apps.connectmobile` | 15 | #332 | — |
| 297 | Homescapes | `com.playrix.homescapes` | 15 | #343 | — |
| 298 | Samsung Secure Folder | `com.samsung.knox.securefolder` | 15 | #57 | — |
| 299 | SHEIN-Shopping Online | `com.zzkko` | 15 | #392 | — |
| 300 | Shopee: Black Friday 2026 | `com.shopee.br` | 15 | #468 | — |
| 301 | Skritter: Write Chinese | `com.inkren.skritter.chinese` | 15 | #328 | — |
| 302 | Snes9x EX+ | `com.explusalpha.Snes9xPlus` | 15 | #151 | — |
| 303 | AppKiller: close apps | `com.redsoft.appkiller` | 14 | #394 | — |
| 304 | Atoms - from Atomic Habits | `app.getatoms.android` | 14 | #198 | — |
| 305 | DuoCards - Vocabulary Builder | `com.duocards.app` | 14 | #407 | — |
| 306 | Farm Heroes Saga | `com.king.farmheroessaga` | 14 | #417 | — |
| 307 | GasBuddy: Find & Pay for Gas | `gbis.gbandroid` | 14 | #388 | — |
| 308 | Hearthstone | `com.blizzard.wtcg.hearthstone` | 14 | #381 | — |
| 309 | Kik — Messaging & Chat App | `kik.android` | 14 | #457 | — |
| 310 | Moises: The Musician's AI App | `ai.moises` | 14 | #139 | — |
| 311 | Samsung Flow | `com.samsung.android.galaxycontinuity` | 14 | #258 | — |
| 312 | Samsung Pass | `com.samsung.android.samsungpass` | 14 | #62 | — |
| 313 | Sleep Cycle: Sleep Tracker | `com.northcube.sleepcycle` | 14 | #460 | — |
| 314 | Squid: Take Notes, Markup PDFs | `com.steadfastinnovation.android.projectpapyrus` | 14 | #518 | — |
| 315 | Too Good To Go: End Food Waste | `com.app.tgtg` | 14 | #158 | — |
| 316 | AlfredCamera Home Security app | `com.ivuu` | 13 | #441 | — |
| 317 | Calculator | `com.miui.calculator` | 13 | #438 | — |
| 318 | Crunchyroll | `com.crunchyroll.crunchyroid` | 13 | #253 | — |
| 319 | Gaminik: Auto Screen Translate | `com.gaminik.i18n` | 13 | #366 | — |
| 320 | German Dictionary for Learners | `de.verbformen.app` | 13 | #463 | — |
| 321 | Hik-Connect - for End User | `com.connect.enduser` | 13 | #36 | — |
| 322 | Home Connect | `com.bshg.homeconnect.android.release` | 13 | #37 | — |
| 323 | JioGames: Play Cloud Games | `com.jio.jiogames` | 13 | #161 | — |
| 324 | Justin Guitar Lessons & Songs | `net.musopia.fourchordsjustin` | 13 | #461 | — |
| 325 | LoveLust: Sex Diary & Tracker | `works.end.LoveLustR` | 13 | #614 | — |
| 326 | Meta Horizon | `com.oculus.twilight` | 13 | #335 | — |
| 327 | Music Speed Changer | `com.smp.musicspeed` | 13 | #542 | — |
| 328 | My Stocks Portfolio | `co.peeksoft.stocks` | 13 | #647 | — |
| 329 | Oura | `com.ouraring.oura` | 13 | #163 | — |
| 330 | Paprika Recipe Manager 4 | `com.hindsightlabs.paprika.android.v3` | 13 | #432 | — |
| 331 | Samsung Smart Switch Mobile | `com.sec.android.easyMover` | 13 | #257 | — |
| 332 | Truck Manager - 2027 | `com.trophygames.truckmanager` | 13 | #311 | — |
| 333 | U: TV Player, Stream & Watch | `uk.co.uktv.dave` | 13 | #641 | — |
| 334 | Video downloader - Story Saver | `instagram.video.downloader.story.saver.ig` | 13 | #318 | — |
| 335 | YouMail: Spam Call Blocker | `com.youmail.android.vvm` | 13 | #339 | — |
| 336 | 3B Meteo - Weather Forecasts | `com.Meteosolutions.Meteo3b` | 12 | #403 | — |
| 337 | Anonymous Chat / AnonChat | `io.anonchat` | 12 | #336 | — |
| 338 | BimmerCode for BMW and MINI | `de.appomotive.bimmercode` | 12 | #292 | — |
| 339 | Collage Maker \| Photo Editor | `photoeditor.layout.collagemaker` | 12 | #493 | — |
| 340 | Compress Image Size KB MB | `com.iloveimg` | 12 | #321 | — |
| 341 | Educato: Exam Prep & Study | `com.educato.educato` | 12 | #313 | — |
| 342 | INCI Beauty - Cosmetics Scan | `com.incibeauty` | 12 | #617 | — |
| 343 | Monke - Habit Game | `com.kitemasters.monkeandroid` | 12 | #207 | — |
| 344 | Resplash - Wallpapers | `com.b_lam.resplash` | 12 | #415 | — |
| 345 | Samsung Find: Location Sharing | `com.samsung.android.app.find` | 12 | #259 | — |
| 346 | Samsung Galaxy Store (Galaxy Apps) | `com.sec.android.app.samsungapps` | 12 | #58 | — |
| 347 | Samsung Theme Park | `com.samsung.android.themedesigner` | 12 | #54 | — |
| 348 | Speakly: Learn Languages Fast | `com.owlab.speakly` | 12 | #583 | — |
| 349 | Stocktwits: Trading Community | `org.stocktwits.android.activity` | 12 | #645 | — |
| 350 | Taobao | `com.taobao.taobao` | 12 | #411 | — |
| 351 | Webull-Trade Stocks & Options​ | `org.dayup.stocks.uk` | 12 | #649 | — |
| 352 | AmpereFlow: Battery Charging | `com.androxus.batterymeter` | 11 | #399 | — |
| 353 | Amplenote | `com.amplenote` | 11 | #327 | — |
| 354 | Any Command: PC Remote Control | `com.polyhistor.remoteme` | 11 | #208 | — |
| 355 | Balance: Meditation & Sleep | `com.elevatelabs.geonosis` | 11 | #605 | — |
| 356 | BBC Weather | `bbc.mobile.weather` | 11 | #171 | — |
| 357 | Cittamobi: Ônibus e Trilhos | `br.com.cittabus` | 11 | #541 | — |
| 358 | Digital Wellbeing | `com.samsung.android.wellbeing` | 11 | #65 | — |
| 359 | Douyin short video (抖音短视频, TikTok) | `com.ss.android.ugc.aweme` | 11 | #33 | — |
| 360 | Evil Hunter Tycoon | `com.superplanet.evilhunter` | 11 | #312 | — |
| 361 | Freebie Alerts: Free Stuff App | `com.rodolfogs.nextdooralerts` | 11 | #382 | — |
| 362 | HeeSay: LGBTQ+ Community | `com.blued.international` | 11 | #562 | — |
| 363 | Kickstarter | `com.kickstarter.kickstarter` | 11 | #266 | — |
| 364 | Learn Languages with Music | `com.elasthink.lyricstraining` | 11 | #199 | — |
| 365 | Mackolik Live Score \| M Scores | `com.kokteyl.mackolik` | 11 | #540 | — |
| 366 | MyTelkomsel – Buy Internet | `com.telkomsel.telkomselcm` | 11 | #517 | — |
| 367 | Pitch Trainer - Ear Training | `com.eartraining.pitchtrainer` | 11 | #462 | — |
| 368 | Riley: Emotion & Mood Tracker | `com.nusretuzman.riley` | 11 | #230 | — |
| 369 | Samsung Cloud | `com.samsung.android.scloud` | 11 | #64 | — |
| 370 | Samsung Sound | `com.sec.android.av.samsungsound` | 11 | #223 | — |
| 371 | Smart Tutor for SAMSUNG Mobile | `com.rsupport.rs.activity.rsupport.aas2` | 11 | #222 | — |
| 372 | Speak English with Loora AI | `com.loora.app` | 11 | #347 | — |
| 373 | Sprechübung | `ai.englishcoach.intensiv` | 11 | #523 | — |
| 374 | Unmatched Air Traffic Control | `com.vector3d.uatc` | 11 | #14 | — |
| 375 | Vigloo - Premier Short Dramas | `com.vigloo` | 11 | #652 | — |
| 376 | YouTube for Android TV | `com.google.android.youtube.tv` | 11 | #130 | — |
| 377 | AMap Global | `com.autonavi.minimap` | 10 | #310 | — |
| 378 | Backrooms Online: Coop Escape | `com.IndieFist.Backrooms.Anomaly` | 10 | #532 | — |
| 379 | Bubble Screen Translate | `com.niven.translator` | 10 | #393 | — |
| 380 | Canva | `com.canva.editor` | 10 | #471 | — |
| 381 | Cell to Singularity: Evolution | `com.computerlunch.evolution` | 10 | #571 | — |
| 382 | Chill Live Wallpaper | `com.chilllive.chillwallpaperproject` | 10 | #603 | — |
| 383 | Computer Science Calculations | `it.Ettore.calcoliinformatici` | 10 | #45 | — |
| 384 | EarGasm: Audio Stories Search | `com.eargasm.search` | 10 | #356 | — |
| 385 | Electrical Calculations | `it.Ettore.calcolielettrici` | 10 | #288 | — |
| 386 | enjoei: compre e venda de tudo | `br.com.enjoei.app` | 10 | #467 | — |
| 387 | EWA: Learn Languages | `com.ewa.ewaapp` | 10 | #444 | — |
| 388 | Fast Notepad | `net.fast_notepad_notes_app.fastnotepad` | 10 | #536 | — |
| 389 | FC Forum: FC Mobile Database | `com.fcmobileforum.com` | 10 | #306 | — |
| 390 | Financial Times: Business News | `com.ft.news` | 10 | #556 | — |
| 391 | Glovo: Food & Grocery Delivery | `com.glovo` | 10 | #340 | — |
| 392 | K MANGA | `com.kodansha.kmanga` | 10 | #504 | — |
| 393 | Lingvano: Sign Language - ASL | `com.lingvano.app` | 10 | #400 | — |
| 394 | Metronome Beats | `com.andymstone.metronome` | 10 | #448 | — |
| 395 | Nice Catch | `com.samsung.android.app.goodcatch` | 10 | #56 | — |
| 396 | Node Motion | `com.shallwaystudio.nodemotion` | 10 | #449 | — |
| 397 | Panorama 360 Camera | `com.vtcreator.android360` | 10 | #320 | — |
| 398 | Remixlive - Make Music & Beats | `com.mixvibes.remixlive` | 10 | #554 | — |
| 399 | Ring - Always Home | `com.ringapp` | 10 | #268 | — |
| 400 | Samsung Accessory Service | `com.samsung.accessory` | 10 | #226 | — |
| 401 | Samsung Digital Wellbeing &amp; Parental Controls | `com.samsung.android.forest` | 10 | #48 | — |
| 402 | Samsung NotiStar | `com.samsung.systemui.notilus` | 10 | #52 | — |
| 403 | Speak: Language Learning | `com.selabs.speak` | 10 | #78 | — |
| 404 | Trailforks | `com.pinkbike.trailforks` | 10 | #534 | — |
| 405 | 2048 | `com.tpcstld.twozerogame` | 9 | #405 | — |
| 406 | Action Notch: Touch The Notch | `com.androxus.touchthenotch` | 9 | #69 | — |
| 407 | AlifBee - Learn Arabic Easily | `tr.com.arabeeworld.arabee` | 9 | #193 | — |
| 408 | Amazing Marvin: ADHD Planner | `com.amazingmarvin.marvin` | 9 | #186 | — |
| 409 | Apple Music | `com.apple.android.music` | 9 | #135 | — |
| 410 | Block Out! - Color Sort Puzzle | `com.grandgames.catblockjam` | 9 | #385 | — |
| 411 | Bugjaeger Mobile ADB - USB OTG | `eu.sisik.hackendebug` | 9 | #84 | — |
| 412 | Careem: Taxi, Food & Delivery | `com.careem.acma` | 9 | #177 | — |
| 413 | DailyBean: Simplest Journal | `com.bluesignum.bluediary` | 9 | #169 | — |
| 414 | Decibel X - Pro Sound Meter | `com.skypaw.decibel` | 9 | #550 | — |
| 415 | Display Assistant | `com.samsung.android.displayassistant` | 9 | #51 | — |
| 416 | GD Vashist - AstroScience | `com.wAstroscience_14514232` | 9 | #633 | — |
| 417 | HappyScribe: AI Notetaker | `com.happyscribe.mobile` | 9 | #319 | — |
| 418 | Islam360: Quran, Hadith, Qibla | `com.islam360` | 9 | #475 | — |
| 419 | Meb : หนังสือดี นิยายดัง | `com.askmedia.meb` | 9 | #326 | — |
| 420 | Medito: Meditation & Sleep | `meditofoundation.medito` | 9 | #281 | — |
| 421 | Musicboard: Letterbox of Music | `com.musicboard` | 9 | #549 | — |
| 422 | NetWall - No VPN/ROOT Firewall | `com.ysy.app.firewall` | 9 | #94 | — |
| 423 | Nike Training Club | `com.nike.ntc` | 9 | #166 | — |
| 424 | PENUP – Drawing-sharing SNS | `com.sec.penup` | 9 | #227 | — |
| 425 | PS Remote Play | `com.playstation.remoteplay` | 9 | #182 | — |
| 426 | PS Remote Play for TV | `com.playstation.remoteplay.tv` | 9 | #180 | — |
| 427 | PS4 Second Screen | `com.playstation.mobile2ndscreen` | 9 | #179 | — |
| 428 | Rabit: Habit Tracker & Planner | `com.blu.rabito` | 9 | #145 | — |
| 429 | Rapido: Bike-Taxi, Auto & Cabs | `com.rapido.passenger` | 9 | #333 | — |
| 430 | RenderZ: FC Mobile Database | `com.fifarenderz.fifarenderzapp` | 9 | #305 | — |
| 431 | Root: Community Chat & Voice | `com.rootapp.mobile` | 9 | #422 | — |
| 432 | Samsung EdgeTouch | `com.samsung.android.app.edgetouch` | 9 | #55 | — |
| 433 | Samsung Food: Meal Planner | `com.foodient.whisk` | 9 | #354 | — |
| 434 | Samsung Level | `com.sec.samsungsoundphone` | 9 | #61 | — |
| 435 | Samsung Routines + | `com.samsung.android.app.routineplus` | 9 | #50 | — |
| 436 | Samsung Shop: Black Friday | `com.samsung.ecomm.global.gbr` | 9 | #231 | — |
| 437 | Satori Reader | `com.braksoftware.SatoriReader` | 9 | #531 | — |
| 438 | Tamasha: Live TV, Movies | `com.spbtv.mobilinktv` | 9 | #580 | — |
| 439 | Tapas – Comics and Novels | `com.tapastic` | 9 | #83 | — |
| 440 | tapmad: Live Sports | `com.tapmad.tapmadtv` | 9 | #578 | — |
| 441 | The Abandoned Planet | `com.snapbreak.theabandonedplanet` | 9 | #498 | — |
| 442 | The Weather Network | `com.pelmorex.WeatherEyeAndroid` | 9 | #474 | — |
| 443 | TV Listings Italy - CisanaTV+ | `com.cisana.guidatv` | 9 | #429 | — |
| 444 | uTalk - Learn 150+ Languages | `com.eurotalk.uTalk` | 9 | #77 | — |
| 445 | Virtual Scoreboard: Keep Score | `com.leonardobortolotti.virtualscoreboard` | 9 | #553 | — |
| 446 | VNeID | `com.vnid` | 9 | #294 | — |
| 447 | XBOX Family Settings | `com.microsoft.xboxfamily` | 9 | #178 | — |
| 448 | 5G Only Network Mode | `com.hunteralex.fivegonly` | 8 | #358 | — |
| 449 | Addons for Minecraft | `com.kayenworks.mcpeaddons` | 8 | #390 | — |
| 450 | Al Quran Indonesia | `com.andi.alquran.id` | 8 | #477 | — |
| 451 | ArduController | `it.Ettore.arducontroller` | 8 | #43 | — |
| 452 | Audio Remote | `com.samsung.samsungband` | 8 | #60 | — |
| 453 | Bring! Grocery Shopping List | `ch.publisheria.bring` | 8 | #371 | — |
| 454 | BritBox: Home of British TV | `com.britbox.us` | 8 | #85 | — |
| 455 | Camera Assistant | `com.samsung.android.app.cameraassistant` | 8 | #53 | — |
| 456 | Capybara Go! | `com.habby.capybara` | 8 | #548 | — |
| 457 | Depop - Buy & Sell Clothes | `com.depop` | 8 | #565 | — |
| 458 | Disney+ | `com.disney.disneyplus` | 8 | #120 | — |
| 459 | Dunk Shot | `com.ketchapp.dunkshot` | 8 | #625 | — |
| 460 | Electrical Cost | `it.Ettore.spesaelettrica` | 8 | #47 | — |
| 461 | Fortelling - Story Writing | `app.fortelling` | 8 | #144 | — |
| 462 | Govee Home | `com.govee.home` | 8 | #277 | — |
| 463 | Gumtree – Buy & Sell | `com.gumtree.android` | 8 | #216 | — |
| 464 | Hadith Encyclopedia | `com.saltanera.hadits` | 8 | #575 | — |
| 465 | Iceraven Browser | `io.github.forkmaintainers.iceraven` | 8 | #71 | — |
| 466 | IMAIOS vet-Anatomy | `net.imaios.vetanatomy` | 8 | #612 | — |
| 467 | Infinite Arabic | `com.jernung.infinite.ara` | 8 | #156 | — |
| 468 | Learn Urdu - Beginners | `com.breboucas.urduparaviajar` | 8 | #91 | — |
| 469 | Mapy.com | `cz.seznam.mapy` | 8 | #287 | — |
| 470 | MyJio: For Everything Jio | `com.jio.myjio` | 8 | #325 | — |
| 471 | Navionics® Boating | `it.navionics.singleAppMarineLakesHD` | 8 | #344 | — |
| 472 | Nest | `com.nest.android` | 8 | #279 | — |
| 473 | Nine - Email & Calendar | `com.ninefolders.hd3` | 8 | #408 | — |
| 474 | PaperKnife Plus - PDF Editor | `paperknife.plus` | 8 | #75 | — |
| 475 | Photovoltaic Calculations | `it.ettoregallina.calcolifotovoltaici` | 8 | #289 | — |
| 476 | PlayStation Messages - Check your online friends | `com.playstation.mobilemessenger` | 8 | #70 | — |
| 477 | Pocket: Save. Read. Grow. | `com.ideashower.readitlater.pro` | 8 | #73 | — |
| 478 | ProCCD - Digital Film Camera | `com.cerdillac.proccd` | 8 | #601 | — |
| 479 | Proton VPN | `ch.protonvpn.android` | 8 | #117 | — |
| 480 | QuickLyric - Instant Lyrics | `com.geecko.QuickLyric` | 8 | #63 | — |
| 481 | RaspController | `it.Ettore.raspcontroller` | 8 | #44 | — |
| 482 | Samsung Keys Cafe | `com.samsung.android.keyscafe` | 8 | #66 | — |
| 483 | Samsung News | `com.samsung.android.app.spage` | 8 | #39 | — |
| 484 | Shuffles by Pinterest | `com.pinterest.shuffles` | 8 | #420 | — |
| 485 | SonarFace | `it.ettoregallina.sonarface` | 8 | #42 | — |
| 486 | StepUp Pedometer Step Counter | `com.thestepupapp.stepup` | 8 | #533 | — |
| 487 | TeraBox | `com.dubox.drive` | 8 | #98 | — |
| 488 | Ticketmaster－Buy, Sell Tickets | `com.ticketmaster.mobile.android.na` | 8 | #87 | — |
| 489 | Tinder | `com.tinder` | 8 | #269 | — |
| 490 | Tiny Decisions | `com.nixwang.tinydecisions` | 8 | #93 | — |
| 491 | Waze | `com.waze` | 8 | #114 | — |
| 492 | Wikiloc - Trails of the World | `com.wikiloc.wikilocandroid` | 8 | #376 | — |
| 493 | Yoga \| Down Dog | `com.downdogapp` | 8 | #618 | — |
| 494 | Zalo | `com.zing.zalo` | 8 | #116 | — |
| 495 | 멜론(Melon) | `com.iloen.melon` | 8 | #552 | — |
| 496 | Al Quran (Tafsir & by Word) | `com.greentech.quran` | 7 | #278 | — |
| 497 | Blackbook: SSC English Vocab+ | `in.qmaths.blackbook` | 7 | #329 | — |
| 498 | Bluetooth Keyboard & Mouse | `io.appground.blek` | 7 | #134 | — |
| 499 | DI.FM: Electronic Music Radio | `com.audioaddict.di` | 7 | #623 | — |
| 500 | Dividend Tracker: Stock Market | `com.divtracker.stockapp` | 7 | #442 | — |
| 501 | DraStic | `com.dsemu.drastic` | 7 | #74 | — |
| 502 | Ethaf إتحاف | `com.ASC.Ethaaf` | 7 | #202 | — |
| 503 | Eventbrite App | `com.eventbrite.attendee` | 7 | #215 | — |
| 504 | Find Me Gluten Free | `com.fmgf.free` | 7 | #454 | — |
| 505 | Fuelmeter - AI Fuel Tracker | `com.yurani.fuelmeter` | 7 | #528 | — |
| 506 | Gauth: AI Study Companion | `com.education.android.h.intelligence` | 7 | #375 | — |
| 507 | Goodnotes: AI Notes, Docs, PDF | `com.goodnotes.android.app` | 7 | #255 | — |
| 508 | Jibreel: Learn Islam App | `com.jibreel.jibreel` | 7 | #263 | — |
| 509 | JKUpdates Jobs, JK News, Mocks | `in.jkupdates.JKUpdates` | 7 | #651 | — |
| 510 | Jolt : Phone App | `com.icubeaccess.phoneapp` | 7 | #642 | — |
| 511 | Just Eat: Food and Shops | `com.justeat.app.uk` | 7 | #264 | — |
| 512 | KFC UKI – Order and Delivery | `com.yum.colonelsclub` | 7 | #639 | — |
| 513 | Lean: AI Macro Tracker | `ai.calorie.tracker` | 7 | #265 | — |
| 514 | Learn Arabic. Speak Arabic | `com.atistudios.italk.ar` | 7 | #194 | — |
| 515 | Lighting Calculations | `it.Ettore.calcoliilluminotecnici` | 7 | #46 | — |
| 516 | Lojong: Meditation & Sleep | `br.com.lojong` | 7 | #357 | — |
| 517 | ManaBox MTG | `skilldevs.com.manabox` | 7 | #609 | — |
| 518 | Mealbird: Macro Meal Planner | `app.mealbird` | 7 | #395 | — |
| 519 | MyDramaList - Asian Drama DB | `com.mydramalist.app` | 7 | #334 | — |
| 520 | Nuki Smart Lock | `io.nuki` | 7 | #217 | — |
| 521 | Pentastic | `com.samsung.android.pentastic` | 7 | #67 | — |
| 522 | PlayStation Family | `com.playstation.ohana.android` | 7 | #181 | — |
| 523 | Postman Mini- API Testing Tool | `com.ace.minipostman` | 7 | #148 | — |
| 524 | Prime Video | `com.amazon.avod.thirdpartyclient` | 7 | #101 | — |
| 525 | PrinterShare | `com.dynamixsoftware.printershare` | 7 | #136 | — |
| 526 | Quran for Android - Quran.com | `com.quran.labs.androidquran` | 7 | #219 | — |
| 527 | Randonautica | `com.randonautica.app` | 7 | #296 | — |
| 528 | Samsung Tips | `com.samsung.android.app.tips` | 7 | #59 | — |
| 529 | Silq - Learn Languages Now | `com.ios.dari.app` | 7 | #157 | — |
| 530 | Spoke Route Planner | `com.underwood.route_optimiser` | 7 | #584 | — |
| 531 | Subway - UK & I | `com.subway.mobile.emea.tuki` | 7 | #638 | — |
| 532 | Tile Club - Match Puzzle Games | `com.gamovation.tileclub` | 7 | #103 | — |
| 533 | Unfold: Story & Reels Maker | `com.moonlab.unfold` | 7 | #124 | — |
| 534 | Voidpet Garden: Mental Health | `com.voidpet` | 7 | #90 | — |
| 535 | WorkingHours Time Tracker | `partl.workinghours` | 7 | #137 | — |
| 536 | Xbox 360 SmartGlass | `com.microsoft.smartglass` | 7 | #72 | — |
| 537 | AccuRadio | `com.slipstream.accuradio` | 6 | #86 | — |
| 538 | Alta Daily: Digital AI Closet | `com.alta` | 6 | #218 | — |
| 539 | Bobble AI Keyboard Memes, Gifs | `com.touchtalent.bobbleapp` | 6 | #484 | — |
| 540 | DataBody: Weight Tracker | `com.dencreak.weightwar` | 6 | #82 | — |
| 541 | EMO Pet | `com.livingai.emopet` | 6 | #275 | — |
| 542 | F-Droid | `org.fdroid.fdroid` | 6 | #35 | — |
| 543 | Gamers GLTool with Game Tuner | `inc.trilokia.gfxtool.free` | 6 | #348 | — |
| 544 | Google Chrome | `com.android.chrome` | 6 | #256 | — |
| 545 | GOV.UK One Login | `uk.gov.onelogin` | 6 | #190 | — |
| 546 | Grok | `ai.x.grok` | 6 | #338 | — |
| 547 | Hamdoku: Sudoku Logic Puzzle | `com.mobirix.hamdoku` | 6 | #650 | — |
| 548 | HBO Max | `com.wbd.hbomax` | 6 | #126 | — |
| 549 | Kalaam - Learn Quranic Arabic | `com.areebb.Kalaam` | 6 | #573 | — |
| 550 | Krakio: Daily Trivia Dive | `com.krillion.app` | 6 | #424 | — |
| 551 | lares 4.0 | `it.kseniasecurity.lares4` | 6 | #41 | — |
| 552 | Lemonlet Water Tracker | `com.lemonpiggy.drinkwater` | 6 | #192 | — |
| 553 | LightElf | `com.canwin.lightelf` | 6 | #40 | — |
| 554 | McDonald's | `com.mcdonalds.mobileapp` | 6 | #209 | — |
| 555 | NetMirror | `app.netmirror.netmirrornew` | 6 | #359 | — |
| 556 | Pillars: Prayer Times & Qibla | `com.pillars.pillars` | 6 | #421 | — |
| 557 | Rain Alarm | `de.mdiener.rain.usa` | 6 | #581 | — |
| 558 | Rise Up: Balloon Game | `com.riseup.game` | 6 | #138 | — |
| 559 | Samsung Kids | `com.sec.android.app.kidshome` | 6 | #49 | — |
| 560 | SET: Card Game & Brain Puzzle | `com.zigdonliad.Sets` | 6 | #132 | — |
| 561 | Skool | `com.skool.skoolcommunities` | 6 | #88 | — |
| 562 | Songkick Concerts | `com.songkick` | 6 | #89 | — |
| 563 | Train App: Easy Ticket Booking | `com.railyatri.in.mobile` | 6 | #607 | — |
| 564 | TrainPal - Cheap Train Tickets | `com.pal.train` | 6 | #153 | — |
| 565 | Valorant Tracker - Valking.gg | `www.valking.gg` | 6 | #558 | — |
| 566 | Whicons - White Icon Pack | `com.whicons.iconpack` | 6 | #196 | — |
| 567 | Allocate Loop | `com.allocatesoftware.loop` | 5 | #282 | — |
| 568 | Blue Light Card: NHS Discounts | `com.bluelightcard.user` | 5 | #261 | — |
| 569 | BNF + BNFC | `com.pharmpress.bnf` | 5 | #195 | — |
| 570 | Dua & Ruqyah (Hisnul Muslim) | `com.ihadis.dua` | 5 | #200 | — |
| 571 | Google Messages | `com.google.android.apps.messaging` | 5 | #108 | — |
| 572 | Home Tester Club | `com.brandpower.htc` | 5 | #280 | — |
| 573 | Influenster | `com.influenster` | 5 | #267 | — |
| 574 | INSMART Health | `com.lefu.insmart` | 5 | #170 | — |
| 575 | iSmartgate Access | `com.ismartgate.app` | 5 | #276 | — |
| 576 | JBL Headphones | `jbl.stc.com` | 5 | #240 | — |
| 577 | JioHotstar | `in.startv.hotstar` | 5 | #291 | — |
| 578 | MYTVOnline+ IPTV Player | `m.formuler.mol.plus` | 5 | #494 | — |
| 579 | NHS App | `com.nhs.online.nhsonline` | 5 | #191 | — |
| 580 | Ninja Arashi 3 | `com.bpg.ninjaarashi3` | 5 | #18 | — |
| 581 | Northern train tickets & times | `org.northernrail.android` | 5 | #271 | — |
| 582 | OLED Control: LG TV Remote | `com.tully.ohledcontrol` | 5 | #81 | — |
| 583 | Pattern Health | `health.pattern.android` | 5 | #150 | — |
| 584 | PerfectSwing:Rally Highlights | `com.perfectswing.tennis` | 5 | #437 | — |
| 585 | Poweramp | `com.maxmpz.audioplayer` | 5 | #28 | — |
| 586 | RingGo: Mobile Car Parking App | `co.uk.ringgo.android` | 5 | #152 | — |
| 587 | Samsung Global Goals | `com.samsung.sree` | 5 | #211 | — |
| 588 | Samsung Music | `com.sec.android.app.music` | 5 | #242 | — |
| 589 | Save, earn, thrive with TOTUM | `com.totum.student` | 5 | #38 | — |
| 590 | Simply Learn Urdu | `simply.learn.urdu` | 5 | #205 | — |
| 591 | SoundCloud | `com.soundcloud.android` | 5 | #111 | — |
| 592 | Speech Recognition & Synthesis | `com.google.android.tts` | 5 | #121 | — |
| 593 | Student Beans: College Deals | `com.studentbeans.studentbeans` | 5 | #201 | — |
| 594 | Telegram | `org.telegram.messenger` | 5 | #113 | — |
| 595 | TfL Go: Plan, Pay, Travel | `uk.gov.tfl.gotfl` | 5 | #154 | — |
| 596 | The Arsenal: Official App | `com.arsenal.official` | 5 | #165 | — |
| 597 | The Hindu: India & World News | `com.mobstac.thehindu` | 5 | #351 | — |
| 598 | Vaporgram Photo & Video Editor | `maa.vaporwave_editor_glitch_vhs_trippy` | 5 | #10 | — |
| 599 | Virtual Shuffle - Truly Random | `org.virock.virtualshufflev2` | 5 | #423 | — |
| 600 | VR Player – 3D 360 & SBS Video | `app.ellipse.vrplayer` | 5 | #6 | — |
| 601 | WEBTOON | `com.naver.linewebtoon` | 5 | #324 | — |
| 602 | Whatnot: Shop, Sell, Connect | `com.whatnot_mobile` | 5 | #79 | — |
| 603 | Whitebook: Decisão Médica | `com.medprescricao` | 5 | #521 | — |
| 604 | Wink | `com.meitu.wink` | 5 | #31 | — |
| 605 | Zwart - Black Icon Pack | `com.blackiconpack.zwart` | 5 | #213 | — |
| 606 | بلال \| Bilal | `com.arabiait.belal` | 5 | #172 | — |
| 607 | AdGuard | `com.adguard.android` | 4 | #23 | — |
| 608 | APKMirror Installer | `com.apkmirror.helper.prod` | 4 | #140 | — |
| 609 | Bumble | `com.bumble.app` | 4 | #25 | — |
| 610 | DramaBox | `com.storymatrix.drama` | 4 | #21 | — |
| 611 | Google | `com.google.android.googlequicksearchbox` | 4 | #364 | — |
| 612 | iPusnas | `mam.reader.ipusnas` | 4 | #595 | — |
| 613 | LINE | `jp.naver.line.android` | 4 | #20 | — |
| 614 | MovieBox TV | `com.community.mbox.tv` | 4 | #22 | — |
| 615 | Screen Translate | `com.spaceship.screen.textcopy` | 4 | #297 | — |
| 616 | ScreenZen | `com.screenzen` | 4 | #127 | — |
| 617 | Shadow Fight 2 | `com.nekki.shadowfight` | 4 | #97 | — |
| 618 | Suno | `com.suno.android` | 4 | #123 | — |
| 619 | YouTube TV | `com.google.android.apps.youtube.unplugged` | 4 | #129 | — |
| 620 | ZEE5 (Android TV) | `com.graymatrix.did` | 4 | #95 | — |
| 621 | 1DM+ | `idm.internet.download.manager.plus` | 3 | #7 | — |
| 622 | Android Auto | `com.google.android.projection.gearhead` | 3 | #15 | — |
| 623 | Anghami | `com.anghami` | 3 | #131 | — |
| 624 | atvTools | `dev.vodik7.atvtools` | 3 | #24 | — |
| 625 | BandLab | `com.bandlab.bandlab` | 3 | #76 | — |
| 626 | CamScanner | `com.intsig.camscanner` | 3 | #100 | — |
| 627 | Coddy | `tech.coddy.coddyapp` | 3 | #104 | — |
| 628 | Cronometer | `com.cronometer.android.gold` | 3 | #30 | — |
| 629 | Deezer | `deezer.android.app` | 3 | #8 | — |
| 630 | DramaWave | `com.dramawave.app` | 3 | #115 | — |
| 631 | Facebook Lite | `com.facebook.lite` | 3 | #4 | — |
| 632 | Flipkart | `com.flipkart.android` | 3 | #363 | — |
| 633 | Gmail | `com.google.android.gm` | 3 | #5 | — |
| 634 | Life360 | `com.life360.android.safetymapd` | 3 | #106 | — |
| 635 | MEGA | `mega.privacy.android.app` | 3 | #26 | — |
| 636 | Minecraft | `com.mojang.minecraftpe` | 3 | #102 | — |
| 637 | MX Player Pro | `com.mxtech.videoplayer.pro` | 3 | #19 | — |
| 638 | My Talking Tom 2 | `com.outfit7.mytalkingtom2` | 3 | #12 | — |
| 639 | Netflix (Android TV) | `com.netflix.ninja` | 3 | #96 | — |
| 640 | Pdb | `pdb.app` | 3 | #11 | — |
| 641 | ReadEra | `org.readera` | 3 | #119 | — |
| 642 | Samsung Notes | `com.samsung.android.app.notes` | 3 | #107 | — |
| 643 | SonyLIV (Android TV) | `com.sonyliv` | 3 | #118 | — |
| 644 | Spotify (TV) | `com.spotify.tv.android` | 3 | #112 | — |
| 645 | Stremio Android TV | `com.stremio.one` | 3 | #105 | — |
| 646 | TIDAL | `com.aspiro.tidal` | 3 | #9 | — |
| 647 | UNO | `com.matteljv.uno` | 3 | #2 | — |
| 648 | VK Video | `com.vk.vkvideo` | 3 | #3 | — |
| 649 | VSCO | `com.vsco.cam` | 3 | #29 | — |
| 650 | Yandex Music | `ru.yandex.music` | 3 | #16 | — |
| 651 | YouTube VR | `com.google.android.apps.youtube.vr.oculus` | 3 | #27 | — |
<!-- AI_PATCH_RANKING_END -->