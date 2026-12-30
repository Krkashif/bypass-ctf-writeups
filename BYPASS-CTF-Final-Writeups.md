# BYPASS CTF — Team Writeups

**Team:** LEARN TO EARN  
**Event:** BYPASS CTF, 26–27 December 2026

Kalke motamuti sara din e CTF niye boshe chilam. Koyekta challenge khub moja lagse, koyekta te matha ghurse. Niche jeshob solve hoise ogular writeup dilam, jemon vabe ami nije solve korsi thik shei flow te, category onujayi sajiye.

Ekta pattern agei bole rakhi: jasuskixd-er onek file challenge-e ek e kathamo chilo — baire layer theke ekta dispatch token ber hoy, tarpor chained record ase. Proti record-e duita kore subproblem, ar ager record-er answer diye porer ta unlock hoy. Shesh record-e flag. Ekbar pattern bujhe gele porer gula shohoj lage, kintu prottek bar prothom layer tai notun kichu shikhay.

## Contents

- **OSINT** (2): The Forgotten Supply Cache, Jackson's Lost Patrol
- **Forensics** (10): Quarantine Ward Six, WLF Courier Intercept, WLF Midnight Dispatch, Firefly Radio Silence, The Silence of Fireflies, Mercy's Last Resonance, Joel's Tuning Fork, A Photograph for Sarah, Ashen Testament, Palimpsest Index
- **Cryptography** (7): Half a Key, The Broken Compass, Palimpsest, Ferrite Cathedral, Number Station, Marlene's Ledger, Forbidden Signal
- **Reverse Engineering** (6): Jackson Gatekeeper, The Machine That Never Ran, Pittsburgh Checkpoint, Hollow Automaton, Emergency Interlock, Saint Mary's Circuit
- **Steganography** (3): The Drawer Ledger, The Brick Tax, Nocturne Relay
- **Hardware** (4): Dead Air, Firefly Pager, Feral Circuit, The Last Witness
- **Miscellaneous** (7): Butter+Flyyy, Firefly Infected Trials, WLF Roll Call, Seraphite Headcount, Cordyceps Census, The Vaccine Courier, The Last Retry
- **Web** (1): Build Games

---

# OSINT

## The Forgotten Supply Cache

Ekta matro Street View frame deya chilo. Reference store-er naam red box diye pixelate kora, ar cache lukano chilo thik ulta diker store-e.

Frame-e onek clue chilo: baame Pret A Manger, daane arekta restaurant, window te health grade "A", door-er upore "44" number, silver-grey marble facade, green-globe subway railing, yellow TWO WAY TRAFFIC AHEAD sign. NYPD car dekhei bujhlam New York.

Prothome 880 3rd Avenue mone hoisilo, kintu oita mirrored chilo, subway railing-o chilo na, "44"-o na. Tarpor onek gula Manhattan Pret location ekta ekta kore Street View te reject korlam. "44" number tai mathay ghurchilo — obscured store ta pray nishchit 44 number-ei.

Break aslo Park Place ar Church Street-e. Pret holo 100 Church St, pashei Salad Box, 44 Park Place. Shob mile gelo: marble facade, vents, subway railing, two-way sign.

Ebar ulta dike ki ache? North side dhore hatlam: City Smoke Shop, 7-Eleven, The UPS Store, parking garage... Prothome UPS Store guess kore reject khailam. Tokhon bujhlam eyeball korle hobe na, Salad Box-er frontage theke perpendicular line tante hobe. Line ta UPS Store ar 7-Eleven-er majhe pore, 7-Eleven-er dike beshi.

**Flag:** `BYPASS_CTF{7_eleven}` — accepted.

Lesson: "across the street" OSINT-e frontage thik moto project korte hoy. Nearest famous store manei facing store na.

## Jackson's Lost Patrol

PNG chobir tEXt chunk-e survey panel lukano chilo, sekhan theke token pailam. HMAC/zlib diye caPT archive khule inner atlas ber holo, plate placement miliye B32 dispatch, tarpor 16ta chained record pair solve kore record 17-e flag.

Puro end-to-end rerun-e ek e flag asche, tai sure chilam.

**Flag:** `BYPASS_CTF{7h3_5n0w_k3p7_0ur_53cr37}`

---

# Forensics

## Quarantine Ward Six

File ta chilo ekta SQLite database, FEDRA ward-er. Upor theke ordinary patient record mone hoileo, record gulay revision history chilo — ar oitai chilo ashol point. Deleted ar overwritten row ashole gayeb hoy nai, committed revision chain-e dekha jay prottek record kivabe change hoise.

Chain gula order-e rebuild kore 22ta sealed note-er path pailam, ekta arekta khule. Shesh note-e flag.

**Flag:** `BYPASS_CTF{7h3_d00r5_cl053d_47_d4wn}`

Lesson: database challenge-e shudhu table-er current state biswas korte nai. History tei golpo thake.

## WLF Courier Intercept

Ebar pcap. Traffic IPv4 layer-e fragmented chilo, tai khule readable string khuje kichui pailam na prothome. Fragment gula reassemble na korle kichui bojha jay na.

Reassembly-r por 9ta WLC4 stream recover ar verify korlam. Prottek verified stream sealed-note chain-e gelo, Ward Six-er motoi pattern, shudhu network wrapper.

**Flag:** `BYPASS_CTF{7h3_3mp7y_ch4nn3l_r3m41n5}`

## WLF Midnight Dispatch

PCAP file. Prothome IPv4 fragment gula reassemble korlam. Ekta control datagram chilo 192.0.2.1 theke, SRCTRL9 magic diye JSON — 7 ta stream er bornona. Fragment gula CRC ar epoch diye validate kore, calibration mask diye unmask kore, round-robin interleave kore zlib inflate korle arekta PCAP ber holo vitore.

Layer 2 te 703 datagram. Besir vag LDA3, kichu FILL decoy, 8 ta LDP3 part ar ekta LDC3 control. LDP3 part gulay duplicate decoy chilo, anchor hash match kore emon ekta combination ei dispatch ber holo. Tarpor 17 ta bundle, prottek tay 2 ta puzzle, answer jora diye porer bundle er key. 18 number bundle e flag.

**Flag:** `BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}`

## Firefly Radio Silence

WAV file, shunte damaged radio-r moto. Stereo channel mixed chilo, alada koratai prothom real step. Vitore 16ta symbol burst chilo, decode kore token pailam.

Token diye inner WAV decrypt holo, setay DTMF/Hamming packet, ar segula 16ta chained record bundle khullo. Prottek layer ager ta verify kore, tai clean decode hoile bujha jay thik pothe achi, guess korte hoy na.

**Flag:** `BYPASS_CTF{7h3_57471c_l34rn3d_70_51n9}`

## The Silence of Fireflies

Tin ta WAV file, prottek ta thik 467,084 bytes, damaged radio transmission-er fragment bola hoise. "They knew we were listening" hint tai bolchilo obvious layer ta trap.

Tin tai 24 kHz, 16-bit mono, ar ashole ekta transmission-er sequential fragment — ekta Morse dash literally file boundary te split hoye ache, oita diyei ordering confirm korlam. Morse layer (700 Hz tone, 70 ms dot, 210 ms dash) clean decode hoye BYPASS_CTF{D0NT_TRUST_Y0UR_34RS} dilo. Decoy flag, thik jemon story warn korsilo.

Real message chilo spectrogram-e. 5.2–8.5 kHz ar 2.0–5.2 kHz noise band-e frequency domain-e glyph aka — Hylian alphabet-e lekha "BYPASS CTF — YOU CAN TRUST SPECTRO".

**Flag:** `BYPASS_CTF{YOU_CAN_TRUST_SPECTRO}`

Eta amar khub bhalo lagse. Decoy ta eto satisfying je theme jete iccha kore, ar title tai bole theme jeo na.

## Mercy's Last Resonance

WAV audio file. Chirp symbol decode kore, MIMO FIR diye ashol source recover kore, pair-difference routing ar subset-sum polarity ledger miliye flag-er okkhor gula sajailam. Fresh rerun-e ek e flag asche.

**Flag:** `BYPASS_CTF{7h3_r3pl4y_4w4k35_wh47_7h3_w0rld_f0r907}`

## Joel's Tuning Fork

WAV file. Chunk gula check korte giye qCFG name ekta custom chunk pailam, vitore JSON config. Calibration impulse theke filter ber holo h = [4,0,-1,0,2]. Tarpor chhoy ta burst — two-tone, phase, chirp, position, amplitude, parallel — prottek ta 19 symbol.

Template matching kore burst gula decode korlam, prottek burst e label map chilo k = (a*x+b) mod 16 type er. Data byte gula hex kore token pailam. Ei token diye notebook er prothom page khullo. Notebook er system ta simple: prottek page er key holo ager answer + salt er SHA256, HMAC stream diye XOR, zlib inflate, sheshe SHA256 check. Ekta ekta kore 19 ta page khullam, last page ei flag.

**Flag:** `BYPASS_CTF{qu137_57r1n95_571ll_51n9}`

## A Photograph for Sarah

BMP file, pray 700 KB, paired photograph-er contact sheet, tiny deliberate difference shoho. Header prothom thekei mittha bolchilo: declare kore 312×19 image (17,838 bytes) kintu file 715,774 bytes. Besir vag file declared image data-r pore lukano.

Visible part-e 8 jora 19×19 grayscale panel — prottek joray reference ar transformed negative. BMP data-r pore PHOT4 JSON block, layout ar sealed notebook shoho. Calibration pixel theke affine coordinate transform (mod 19) ar brightness transform (mod 251) pailam. Readout pixel gula joray joray ±1 kore alada, ar oi difference guloi bit: 320 bit, mane 80 hex character-er token.

Token diye sealed notebook khullo: 21ta chained page, prottek ta HMAC-SHA256 keystream diye XOR, key holo SHA256(previous answer || salt), zlib inflate, prottek page-e SHA-256 verify. Page 21-e flag.

**Flag:** `BYPASS_CTF{4_m3m0ry_7h3_w0rld_c4nn07_3r453}`

Lesson: file size header-er claim-er shathe mile kina, age check korte hoy.

## Ashen Testament

.img file-er vitore ASHN2 volume. CLK2/HIX2/PLF2 chain dhore dispatch token, tarpor 54ta chained PLX4/PLR4 record pair solve kore record 55-e flag. Fresh rerun-e ek e flag reproduce hoise.

**Flag:** `BYPASS_CTF{ashen_testament_f2bb92ca22d2d6683f745cf3da6b7e86}`

## Palimpsest Index

.img file-e PALM2 volume, CLK2/HIX2/PLF2 chain dhore dispatch pailam. Tarpor PLX4 record 1–60, prottek tay duita subproblem, record 61-e flag. Alada verify script diye puro chain jachai korsi.

**Flag:** `BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}`

---

# Cryptography

## Half a Key

Eta amar favourite crypto solve chilo event-er. RSA modulus ar ekta prime-er high bits deya, 200 low bits unknown. Thik Coppersmith method-er setup — lattice attack diye prime-er missing part recover kore modulus factor korlam.

Ciphertext ta chilo AES-CTR, key holo recovered prime-er prothom 16 byte, zero counter. Plaintext re-encrypt kore given ciphertext-er shathe mile gelo, tai doubt chilo na.

**Flag:** `BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}`

## The Broken Compass

HTML file-er vitore puzzle ta chilo ekta turning grille cipher — chhidro wala template ghuriye ghuriye okkhor porle message ber hoy. Flag-er vitorei cipher-er naam lukano chilo. Grille-er char ta rotation miliye puro text pora gese, kono okkhor bad pore nai.

**Flag:** `BYPASS_CTF{IT_WAS_TURNING_GRILLE_CIPHER_007}`

## Palimpsest

Purono cipher machine-er wiring jana chilo, kintu wheel gula kivabe agay seta hariye gesilo. Calibration trace ar sample message theke stepping mechanism reconstruct korlam: ekta wheel-er stored direction ultay jay jokhon tar notun window ager wheel-er notun window-er cheye chhoto hoy. Seta diye final message decrypt kore key ber kore encrypted flag khullam.

Sample message-er 338/338 okkhor, 38/38 word-end window, 21/21 short-record window milse, AES-256-GCM tag-o verify hoise. Tobe flag ta cutoff-er pore pouchaisilo, tai platform acceptance confirm hoy nai.

**Flag:** `BYPASS_CTF{the_quill_remembers_which_way_it_last_turned}`

## Ferrite Cathedral

JSON, bench row deya a,b,c,(ab+c) mod p format e, kintu p deya nai. Pairwise GCD kore p ber holo 65539. 18 ta row er moddhe 3 ta decoy.

Duta stream, prottek tay tag ar export affine encoding e lukano. Calibration diye encoding ber kore ulta kore S = f+g ar P = f*g pailam, f ar g degree 9 polynomial. Sample gulay o decoy chilo, 44 tar moddhe 37 ta fit kore. S ar P theke h = f-g ber kore f,g alada korlam. Coefficient gula u16be te sajale dispatch ber holo, CRC match korlo.

Tarpor sei ek e archive chain: 61 record, 120 puzzle, last e flag.

**Flag:** `BYPASS_CTF{ferrite_cathedral_37dce52831380bc71f42511bdab8c12c}`

## Number Station

beacon.json e p, g=2, A=g^x mod p, ar flag ciphertext. p 525 bit, kintu p-1 factor kore dekhlam 2 gun 16 ta prime, prottek ta pray 2^32 size er. Mane Pohlig-Hellman er jonno perfect.

Prottek factor er jonno BSGS chaliye CRT diye x ber korlam, verify korlam pow(2,x,p)==A. Tarpor key holo SHA256(x er 66 byte) er prothom 16 byte, AES-128-CTR zero IV diye decrypt korlei flag.

**Flag:** `BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}`

## Marlene's Ledger

JSON file, char ta calibration puzzle. Prothom ta linear register matrix over F257, ditiyo ta damaged polynomial over F65537 — koyekta row corrupt chilo, ogula bad diye coefficient ber korte hoise. Tritiyo CRT residue seal, choturtho subset-moment indices.

Char ta answer ekshathe compact JSON baniye SHA256 korle token. Tarpor ager challenge er motoi notebook, ebar 24 page. Prottek page er answer porer page khule. Last page e flag.

**Flag:** `BYPASS_CTF{m3rcy_w45_n3v3r_4_num83r}`

## Forbidden Signal

Duita single-block ciphertext, ek e 12-byte nonce, duitai empty AAD — classic AES-GCM forbidden attack. Single block-er jonno tag = C·H² ⊕ L·H ⊕ S, jekhane S shudhu nonce-er upor depend kore. Duita tag equation XOR korle S ar L cancel hoye jay: tag1 ⊕ tag2 = (C1 ⊕ C2)·H². Tai H² = (tag1 ⊕ tag2)/(C1 ⊕ C2) GF(2^128)-e, ar H = sqrt(H²), 127 bar repeated squaring kore. Ekta subtle jinish-e onek time gese: GCM-er GF identity holo 1<<127, 1 na — 1 use korle inverse chupchap bhul hoy, crash kore na.

Real AES-GCM encryption diye pipeline verify korsi, recovered H real H-er shathe exact milse. Challenge data te apply kore duita message thekei S ber kore dekhlam S1 == S2, mane H thik. H ar S diye target_aad "checkpoint-clear-signal" ar target_ct-er jonno forged valid tag banailam, AES key na chhuyei.

Forged tag: `053407e2800721e405e47803e978b8a6`

**Flag:** `BYPASS{053407e2800721e405e47803e978b8a6}`

---

# Reverse Engineering

## Jackson Gatekeeper

Custom opcode setup. Opcode gula permuted chilo, tai program soja porle bhul bojha jay — jeta ek jinish mone hoy, ashole arek jinish kore.

Permutation ta ber korar por program 21ta sealed note por por khullo. Shotti bolte, besir vag time gese prothom reading ta biswas na korte shikhte.

**Flag:** `BYPASS_CTF{7h3_l47ch_k3p7_175_pr0m153}`

## The Machine That Never Ran

Ekta ELF binary. Run korle ekta tray dekhay 5x6 grid e digit, ar bole plunger cell (2,0) te strike kore, wind spring 7 turn, resting tray ta input dite hobe.

Binary disassemble kore part type gula ber korlam: X, B, L, F — prottek tar port alada, orientation onujayi ghure. Strike er niyom: face port e na thakle kichu hoy na, thakle rotate kore, ditiyo strike e ulta dike ghure, ar propagation hoy nirdisto order e.

Niyom gula Python e simulate kore 7 turn chalailam. Resting tray ta binary te dilei flag print korlo.

**Flag:** `BYPASS_CTF{the_machine_that_never_ran_remembers_who_moved_first}`

## Pittsburgh Checkpoint

.cvm file, custom VM. Header e JSON: 16-bit register, 8 register, 16 memory cell, 16 ta operation. 9 ta module, prottek tar opcode alada ar register mapping o alada. Calibration diye prottek module er opcode map ber korlam, 27 ta program chaliye terminal state gula hash kore token.

Archive decrypt kore layer 2: arekta chhoto VM, encoding XOR kora. 6500 instruction er program ulta dike chaliye initial frame ber korlam, vitore dispatch. Layer 3 te 17 ta record, 16 bundle e 32 puzzle, last e flag.

**Flag:** `BYPASS_CTF{7h3_8r0k3n_9473_r3m3m83r5}`

## Hollow Automaton

1.6 MB .cvm file — abandoned FEDRA controller-er custom virtual machine dump. Header string gulay layout bujha jay: "CVM3HEAD", "80 unsigned byte cells; mod 256", section ASMB, TRCE, PROG, TERM, ar initial frame format CV | length:u8 | data | crc32be | padding. Instruction set-e XOR, ADD, ROL, SWAP, MIX, MUL, XORMIX chilo.

Prothome file ta TLV section hishebe parse korlam. TRCE section tai gift: 100ta execution trace, prottek tay before-state 80 cell, physical instruction bytes, ar exported after-state. Input/output pair thakle encoding guess na kore deduce kora jay. Physical instruction holo [b_enc, a_enc, opcode_enc], operand-e affine/cubed transform ar permuted opcode map. 100ta trace-er biporite encoding fit kore 8000 output cell exact reproduce korlam — tokhoni bujhlam model thik.

Encoding bujhe 6,500-instruction PROG TERM section theke ulta dike reverse kore initial frame recover korlam. Vitore dispatch token, ar frame-er CRC32 verify hoilo, mane reversal clean.

Tarpor archive: 55ta chained record, prottek ta SHAKE256 stream diye XOR, key "HA" || sequence || previous answers, zlib inflate. Record 1–54-e mot 108ta puzzle, prottek answer porer record-er key. Record 55-e flag.

**Flag:** `BYPASS_CTF{hollow_automaton_02be89f94ee7acaa85671ca7c3b50e9f}`

Trace guloi ashol challenge chilo. Encoding trace data theke ber hoye gele bakita patience.

## Emergency Interlock

Deya chilo ekta .vcd file, hardware waveform. Dosh ta module-er signal sample kore 90-byte token ber korlam. Token diye 21ta chained sealed notebook page khule, majher 20ta subproblem solve kore sheshe flag. Chain-er prottek record ager answer diye decrypt hoise — ekta bhul hoilei porer ta khulto na.

**Flag:** `BYPASS_CTF{0n3_m0r3_h34r78347}`

## Saint Mary's Circuit

Abar VCD file, ebar 16ta outer module theke 192-byte token. Seta diye SEALED9 archive decrypt kore vitore arekta VCD pailam. Tarpor 20ta chained record-e mot 40ta subproblem solve kore record 21-e flag. Inner VCD ar record chain duitai puro milse.

**Flag:** `BYPASS_CTF{7h3_pul53_r3fu53d_70_d13}`

---

# Steganography

## The Drawer Ledger

PNG chobir palette-e duplicated color chilo — sekhan theke char ta hidden "ink class" ar lukano instruction ber hoy. Pixel unshuffle kore DRWR payload, tar vitore tin ta orthogonal 16×16 Latin grid. Sheshe ekta corrupted Boolean function-ke Reed–Muller majority decoding diye thik kore flag decrypt korlam. Majority decoding-er por function ta consistent hoise, flag pora gese.

**Flag:** `BYPASS_CTF{l457_5p00n_54v3d_c1v1l1z4710n}`

## The Brick Tax

Prothome image ta khule kichui bujhlam na, just ekta boro chobi. Pore channel gula alada kore dekhlam G-R ar G-B difference gula 0,2,4,6 er moddhe ghura fera kore, ar 6x6 block dhore constant. Mane chobir vitore ashole duta 353x353 grid lukano.

Duta grid er moddhe relation khujte giye dekhlam ekta affine map modulo 353 diye ekta arektar upor boshe. Align kore XOR korar por instruction ber holo, shathe 10x10 array te 24x24 size er stone. Stone gula jora lagano tai ashol kaj chilo — prottek stone er seam e Hamming(15,11) ID chilo, oigula match kore wall banailam. Wall er hash receipt er shathe mile gelo, tokhon bujhlam thik pothe achi.

Erpor stone er core theke JSON receipt, domino tiling er optimization problem. CP-SAT diye solve kore minimum cost hubuhu mile gelo 340037. Oikhan theke keystream baniye last stage decrypt korlam, sealed blob er hash o match korlo.

**Flag:** `BYPASS_CTF{0n3_p3bbl3_07h3r_w4y_70_v1c70ry}`

## Nocturne Relay

Eta ager Dead Air type er, kintu boro. Stereo WAV, DTMF L-R channel e, frequency scale pray 0.9756. nrly chunk e protocol er JSON: pilot, sync, Hamming(7,4) column interleaving, packet format shob deya.

8 ta packet decode hoilo, kintu idx 1 ar 4 er duplicate chilo decoy. Stream CRC32 match kore emon combination khuje dispatch ber korlam. Tarpor nIDX archive: 61 ta record, 60 ta bundle e 120 ta puzzle. Ektu time lagse but chain ta ekbar dhore felle bakita routine. Last bundle e flag.

**Flag:** `BYPASS_CTF{nocturne_relay_155faf4e66694bf62f8d6094d2c275e6}`

---

# Hardware

## Dead Air

UART line-er VCD capture, kintu baud rate deya nai. Waveform-e pulse width mepe pailam 23456 baud — standard rate na, tai usual guess gula fail korsilo. Timing thik hoile byte gula clean decode hoilo.

**Flag:** `BYPASS_CTF{B4UD_R4T3_1S_NOT_G1V3N}`

Flag tai challenge-er hashi, 9600 ba 115200 assume korar jonno.

## Firefly Pager

Etay decoy flag plain sight-e chilo: `BYPASS_CTF{WR0NG_D3C0Y_PATH}`. Finished mone hoy bole tempting, kintu naam tai bole dey eta ki. Pager data te ashol call graph follow kore real ta pailam.

**Flag:** `BYPASS_CTF{F0LLOW_THE_C4LL_GR4PH}`

## Feral Circuit

14 MB VCD waveform file — underground lab-er salvaged electronic recorder. Header-e signal CLK(1), MODE(2), REF(8), BUS(8), ARCHIVE(256), shathe CONTROL JSON-e puro scheme: 55 record, stream holo XOR with SHAKE256(domain "FC" || sequence u32be || previous answers) plus zlib, transport VCD rising-CLK sample.

Mode gula important chilo. MODE 0 te REF-e known logical value, BUS-e physical value, fixed bit permutation/XOR ar egaro ta faulty probe bit shoho. MODE 1-e recovered dispatch bytes. MODE 2 te archive, 256-bit big-endian word hishebe.

49,382ta rising clock edge sample korlam: MODE 0 te 80, MODE 1-e 57, MODE 2 te 49,245. MODE 0 pair theke bit permutation ar XOR mask deduce korlam, thik egaro ta faulty bit identify kore bad dite hoise — oi faulty bit miss korle downstream shob chupchap corrupt hoye jay. Correction MODE 1-e apply kore anchor dispatch string pailam, CRC32 header-er value-r shathe milse, tai archive-e haat deyar agei extraction verified chilo.

Archive 55ta length-prefixed record-e bhag hoilo. Record 1–54-e 108ta puzzle, prottek decryption ager answer verify kore, Hollow Automaton-er motoi chained design. Record 55-e flag.

**Flag:** `BYPASS_CTF{feral_circuit_73fbfc602356d5cc79253748c5511ec1}`

Pray ek ghonta lagse, besir vag faulty-bit deduction-e. CRC anchor check ta corrupted archive-er pichone ghora theke bachailo.

## The Last Witness

Set-er moddhe amar jonno hardest. Zip-e board netlist, 8051 firmware image (reader.bin, 32 KB), continuity ar code-probe CSV, duita oscilloscope capture VCD format-e, ar submission file. Flag format BYPASS_CTF{sha256_digest} — mane flag tai recovered byte stream-er hash, prottek byte exact hote hobe.

Prothom problem: ROM scrambled. Continuity ar code-probe data diye address/data permutation ber korlam — [6,13,0,10,8,1,12,4,15,3,11,9,2,14,5,7] — firmware unscramble korlam.

Tarpor scope capture. Duitatei UART traffic, truncated frame ar valid CRC shoho decoy duplicate counter shoho. Prottek duplicated counter-er jonno bujhte hoise konta genuine. Recovered BBSRAM content GF(2) linear system hoilo — rank 8144, consistent — baki 48ta alias bit checksum frame (f6 14 a8 2b e0 3d) ar CRC-8 check diye resolve korlam.

Recovered memory theke latest generation holo generation 0, complete record group serial 65528–65535, 0–7, 8–15, 16–23. ADC transform invert kore 32ta record pailam, prottek ta marker- ar CRC-8-valid. Segula mile 384-byte stream, setar hash ei flag.

**Flag:** `BYPASS_CTF{9a549df95f703b1ba88fcc1f1137edc48697ca629dc99dc12a2ce4c726b2729f}`

Flag hash hoile partial credit nai, "close enough"-o nai — prottek layer-e CRC check chilo bolei result ta biswas korsi.

---

# Miscellaneous

## Butter+Flyyy

Panch ta image slice, prothome order korte hoise — order ta spell kore "i am a good boy". Oi sequence-e sajanor por e LSB extraction readable kichu dilo. File order-e extract korle shudhu noise asto, ordering niye proshno korte ektu time gese.

**Flag:** `BYPASS_CTF{YOu_GOt_FlaG}`

## Firefly Infected Trials

File ta JSON "notebook", abandoned Firefly hospital-er, pray 300 KB. Register section-e encryption-er bornona, first_experiment, tarpor 33ta sealed_experiments, sheshe sealed_archive.

Register scheme ta bole dise: prottek page-er key holo previous solved result-er canonical JSON-er SHA256 (compact separators, ensure_ascii, no trailing newline). Keystream SHA3-256(key || nonce || counter u32 big-endian), ciphertext-er shathe XOR, ar prottek page-e plaintext-er SHA256 digest, jate age verify kore egono jay.

Puro tai chain: page 1 solve, answer hash, seta page 2 khule, evabei. Puzzle gula logic ar chhoto crypto mix — prothom set-e 33ta. Prottek step-e digest check thakay challenge ta fair; decryption digest-er shathe na mille previous answer bhul, full stop. Guess kore egono jay na.

33 number page-er por archive token pailam. Sealed archive base64 ciphertext, HMAC-SHA256 counter stream diye XOR, key SHA256(token), zlib inflate. Vitore ditiyo chained set: 20 batch, prottek tay 2 case, SHAKE256-keyed ek e bhabe. Batch 20 decrypt hoye flag.

**Flag:** `BYPASS_CTF{7h3_1mp05518l3_m4ch1n3_dr34m3d}`

Besir vag kaj chilo careful thaka: canonical JSON thik moto, counter endianness thik, ar prottek digest verify kore tobei answer biswas kora.

## WLF Roll Call

WLF settlement-er CSV register: district record, sealed page, ar archive. Register row chain ta bornona kore — prottek page-er key previous solved result-er canonical JSON-er SHA256, keystream BLAKE2b(nonce || counter) — ar prothom district record open chilo: Watchtower census-er 6×6 skyscraper puzzle.

Sekhan theke 35ta chained district puzzle por por: Latin square, Binairo, star battle, Shikaku, mines, tents, Hashi, Kakuro, Slitherlink, queens, domino, Hidato, KenKen aro onek. Besir vag CP-SAT diye solve korsi, prottek page-er SHA-256 plaintext digest verify kore egisi, jate bhul answer chupchap chain poison korte na pare. Page 36 decrypt hoye archive token dilo.

Archive base64 chunk, HMAC-SHA256 stream diye XOR, key SHA256(token), zlib inflate, SHA-256 archive row-er value-r shathe exact milse. Vitore Sudoku plus glyph record theke dispatch string, tarpor 18ta chained record, prottek tay duita puzzle — killer Sudoku, seating/TSP, job-shop dispatch, nonogram, stable matching, min-cost flow, QAP, exact cover, aro. Prottek record-er zlib inflate success manei previous answer exact chilo. Terminal record soja flag-e decrypt hoilo.

**Flag:** `BYPASS_CTF{3v3ry_m1551n9_f4c3_m4773r3d}`

Eta event-er longest solve chilo. Structure fair — prottek stage nijei verify kore — kintu poriman onek, ekta ekta verified page dhorei egote hoy.

## Seraphite Headcount

CSV census data te tin ta puzzle chilo — ekta Latin square, ekta procession ordering, ar ekta witness-bit vector. Tin tar answer compact JSON akare hash kore token banailam, seta diye sealed 21-page notebook chain solve kore flag. Hash millei notebook khulse, mane tin ta answer ei thik chilo.

**Flag:** `BYPASS_CTF{n0_0n3_15_ju57_4_num83r}`

## Cordyceps Census

CSV te Sudoku/glyph dispatch puzzle solve kore token, tarpor 54ta chained record — prottek tay duita subproblem, mot 108ta answer. Record 55 decrypt hoye flag. Fresh kore puro solver abar chaliye hubuhu ek e flag asche.

**Flag:** `BYPASS_CTF{cordyceps_census_d2cb6be32e9057854b43abc5ade69799}`

## The Vaccine Courier

.dat file-er vitore panch ta error-correcting record chilo. Segula decode kore 22ta chained notebook page ek e kore unlock korlam — prottek page-er answer porer page-er chabi. Shesh page-e flag. Puro chain abar chaliye ek e flag asche.

**Flag:** `BYPASS_CTF{50m3wh3r3_83y0nd_7h3_w4ll}`

## The Last Retry

88 second-e 24ta hand-gesture round. Camera charai khelar jonno ekta console script banailam jeta nijer browser-e paste kore chalailam — script 21-landmark gesture template baniye POST /api/run-e rotating token shoho pathay. Majhkhane HTTP 413 error thik korte hoise (shobshomoy 6ta sample, coordinate 3 decimal-e round, error hoile auto-restart). Chaliye dekhlam kaj kore, challenge tile green/solved hoilo.

Flag ta platform-ei submit hoise, ekhane alada kore lekha nai.

---

# Web

## Build Games

Website challenge. Demo account priya/priya123 diye login kore arcade dekhlam, leaderboard, player card /player/8. Staff er card private dekhacchilo, link nai.

Player ID gula guess kore /player/1 e gelam — staff er ID 1. IDOR, private vault shoho shob dekha gelo, master code shoho.

**Flag:** `BYPASS_CTF{1d0r_pl4y3r_l0ck3r_1d_sw4p}`

---

Shesh kotha: jasuskixd er challenge gula te ekta pattern ache — prothome ekta boro layer, tarpor dispatch, tarpor puzzle chain. Ekbar pattern bujhe gele porer gula shohoj lage. Kintu prottek bar prothom layer tai notun kichu shikhay.
