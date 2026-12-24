<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 92 dari 151
FILE-INI          : part_092_dari_151.md
KATA-GLOBAL       : #376,946 s.d. #381,537 dari 650,101 kata (4,592 kata)
SHA256-ISI        : 5251116bb5a6
ID-MASUK          : [BATAS-091]  <-- cocokkan dengan ID-KELUAR di akhir part_091_dari_151.md
TERSAMBUNG-DARI   : part_091_dari_151.md (berakhir di kata global #376,945)
AKHIR-BAGIAN-LALU : "... lamanya jika masih ingin disimpan). Kamu juga bisa langsung memindahkannya lewat sudo mv di terminal."
AWAL-BAGIAN-INI   : "Verifikasi: Semua folder plugin yang kamu pilih sudah berada langsung di /plugins/ (sejajar dengan file ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Verifikasi: Semua folder plugin yang kamu pilih sudah berada langsung di /plugins/ (sejajar dengan file .jar), sedangkan sisa folder cadangan yang tidak terpakai masih tertinggal di _hasil_extract.

Uji nyalakan server, lalu bersihkan arsip dan folder sementara.
Nyalakan kembali TRPL Survival dari Panel Pterodactyl dan perhatikan log Console saat startup. Jika semua plugin termuat normal dan tidak ada data yang tertinggal di _hasil_extract, hapus kedua sisa file besar tersebut (tindakan ini permanen):

Bash
DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
sudo rm -rf "$DIR/ViaVersionStatus.zip" "$DIR/_hasil_extract"
Verifikasi: Server TRPL Survival menyala tanpa error pembacaan config/database, dan setelah /plugins dimuat ulang, ViaVersionStatus.zip serta _hasil_extract sudah tidak ada di daftar file.

Catatan tambahan untuk InteractiveChatDiscordSrvAddon/libs/ dan Plan/libraries/: tidak wajib ikut dipindah karena masing-masing plugin akan mengunduh ulang library-nya saat dibutuhkan, kecuali ingin menghindari proses unduh ulang di startup pertama. Jika saat langkah 1 unzip memunculkan pesan error offset/kompresi, tempelkan pesan errornya ke sini.

evankece325@evknz:~$ DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"

sudo mkdir -p "$DIR/_hasil_extract"

sudo unzip -q "$DIR/ViaVersionStatus.zip" -x ".paper-remapped/*" -d "$DIR/_hasil_extract"

sudo chown -R pterodactyl:pterodactyl "$DIR/_hasil_extract"

sudo du -sh "$DIR/_hasil_extract"

sudo ls -1 "$DIR/_hasil_extract" | wc -l

file #1: bad zipfile offset (local header sig): 0

file #2: bad zipfile offset (local header sig): 79

file #3: bad zipfile offset (local header sig): 704

file #4: bad zipfile offset (local header sig): 780

file #5: bad zipfile offset (local header sig): 232049

file #6: bad zipfile offset (local header sig): 232131

file #7: bad zipfile offset (local header sig): 232283

file #8: bad zipfile offset (local header sig): 232386

file #9: bad zipfile offset (local header sig): 232494

file #10: bad zipfile offset (local header sig): 233589

file #11: bad zipfile offset (local header sig): 234575

file #12: bad zipfile offset (local header sig): 235670

file #13: bad zipfile offset (local header sig): 236899

file #14: bad zipfile offset (local header sig): 238110

file #15: bad zipfile offset (local header sig): 239070

file #16: bad zipfile offset (local header sig): 240046

file #17: bad zipfile offset (local header sig): 241131

file #18: bad zipfile offset (local header sig): 242146

file #19: bad zipfile offset (local header sig): 242254

file #20: bad zipfile offset (local header sig): 243359

file #21: bad zipfile offset (local header sig): 244354

file #22: bad zipfile offset (local header sig): 245459

file #23: bad zipfile offset (local header sig): 246696

file #24: bad zipfile offset (local header sig): 247898

file #25: bad zipfile offset (local header sig): 248867

file #26: bad zipfile offset (local header sig): 249853

file #27: bad zipfile offset (local header sig): 250942

file #28: bad zipfile offset (local header sig): 251969

file #29: bad zipfile offset (local header sig): 326567

file #30: bad zipfile offset (local header sig): 331758

file #31: bad zipfile offset (local header sig): 332693

file #32: bad zipfile offset (local header sig): 332777

file #33: bad zipfile offset (local header sig): 338156

file #34: bad zipfile offset (local header sig): 442544

file #35: bad zipfile offset (local header sig): 546034

file #36: bad zipfile offset (local header sig): 546116

file #37: bad zipfile offset (local header sig): 11294010

file #38: bad zipfile offset (local header sig): 11294084

file #39: bad zipfile offset (local header sig): 11294495

file #40: bad zipfile offset (local header sig): 11294578

file #41: bad zipfile offset (local header sig): 11294776

file #42: bad zipfile offset (local header sig): 11295050

file #43: bad zipfile offset (local header sig): 11295340

file #44: bad zipfile offset (local header sig): 11295489

file #45: bad zipfile offset (local header sig): 11295697

file #46: bad zipfile offset (local header sig): 11295786

file #47: bad zipfile offset (local header sig): 11295965

file #48: bad zipfile offset (local header sig): 11296135

file #49: bad zipfile offset (local header sig): 11296368

file #50: bad zipfile offset (local header sig): 11296519

file #51: bad zipfile offset (local header sig): 11296718

file #52: bad zipfile offset (local header sig): 11296932

file #53: bad zipfile offset (local header sig): 11297103

file #54: bad zipfile offset (local header sig): 11297256

file #55: bad zipfile offset (local header sig): 11297436

file #56: bad zipfile offset (local header sig): 11297593

file #57: bad zipfile offset (local header sig): 11297755

file #58: bad zipfile offset (local header sig): 11297977

file #59: bad zipfile offset (local header sig): 11298160

file #60: bad zipfile offset (local header sig): 11298332

file #61: bad zipfile offset (local header sig): 11298427

file #62: bad zipfile offset (local header sig): 11298621

file #63: bad zipfile offset (local header sig): 11298841

file #64: bad zipfile offset (local header sig): 11299015

file #65: bad zipfile offset (local header sig): 11299188

file #66: bad zipfile offset (local header sig): 11299362

file #67: bad zipfile offset (local header sig): 11299552

file #68: bad zipfile offset (local header sig): 11299733

file #69: bad zipfile offset (local header sig): 11299896

file #70: bad zipfile offset (local header sig): 11300100

file #71: bad zipfile offset (local header sig): 11300325

file #72: bad zipfile offset (local header sig): 11300500

file #73: bad zipfile offset (local header sig): 11300660

file #74: bad zipfile offset (local header sig): 11300835

file #75: bad zipfile offset (local header sig): 11301069

file #76: bad zipfile offset (local header sig): 11301242

file #77: bad zipfile offset (local header sig): 11301414

file #78: bad zipfile offset (local header sig): 11301612

file #79: bad zipfile offset (local header sig): 11301701

file #80: bad zipfile offset (local header sig): 11301881

file #81: bad zipfile offset (local header sig): 11302115

file #82: bad zipfile offset (local header sig): 11302270

file #83: bad zipfile offset (local header sig): 11302489

file #84: bad zipfile offset (local header sig): 11303176

file #85: bad zipfile offset (local header sig): 11303260

file #86: bad zipfile offset (local header sig): 11304765

file #87: bad zipfile offset (local header sig): 11305060

file #88: bad zipfile offset (local header sig): 11306259

file #89: bad zipfile offset (local header sig): 11307361

file #90: bad zipfile offset (local header sig): 11341610

file #91: bad zipfile offset (local header sig): 11341690

file #92: bad zipfile offset (local header sig): 11347751

file #93: bad zipfile offset (local header sig): 11347831

file #94: bad zipfile offset (local header sig): 11348134

file #95: bad zipfile offset (local header sig): 11348226

file #96: bad zipfile offset (local header sig): 11348325

file #97: bad zipfile offset (local header sig): 11348659

file #98: bad zipfile offset (local header sig): 11348974

file #99: bad zipfile offset (local header sig): 11349310

file #100: bad zipfile offset (local header sig): 11349643

file #101: bad zipfile offset (local header sig): 11349973

file #102: bad zipfile offset (local header sig): 11350311

file #103: bad zipfile offset (local header sig): 11350644

file #104: bad zipfile offset (local header sig): 11350966

file #105: bad zipfile offset (local header sig): 11351066

file #106: bad zipfile offset (local header sig): 11351407

file #107: bad zipfile offset (local header sig): 11351748

file #108: bad zipfile offset (local header sig): 11352097

file #109: bad zipfile offset (local header sig): 11352450

file #110: bad zipfile offset (local header sig): 11352789

file #111: bad zipfile offset (local header sig): 11353129

file #112: bad zipfile offset (local header sig): 11353488

file #113: bad zipfile offset (local header sig): 11353831

file #114: bad zipfile offset (local header sig): 11354190

file #115: bad zipfile offset (local header sig): 11354544

file #116: bad zipfile offset (local header sig): 11354885

file #117: bad zipfile offset (local header sig): 11355230

file #118: bad zipfile offset (local header sig): 11355576

file #119: bad zipfile offset (local header sig): 11355934

file #120: bad zipfile offset (local header sig): 11356292

file #121: bad zipfile offset (local header sig): 11356636

file #122: bad zipfile offset (local header sig): 11356736

file #123: bad zipfile offset (local header sig): 11357049

file #124: bad zipfile offset (local header sig): 11357372

file #125: bad zipfile offset (local header sig): 11357704

file #126: bad zipfile offset (local header sig): 11358050

file #127: bad zipfile offset (local header sig): 11358151

file #128: bad zipfile offset (local header sig): 11358506

file #129: bad zipfile offset (local header sig): 11358859

file #130: bad zipfile offset (local header sig): 11359216

file #131: bad zipfile offset (local header sig): 11359579

file #132: bad zipfile offset (local header sig): 11359934

file #133: bad zipfile offset (local header sig): 11360295

file #134: bad zipfile offset (local header sig): 11360641

file #135: bad zipfile offset (local header sig): 11360996

file #136: bad zipfile offset (local header sig): 11361095

file #137: bad zipfile offset (local header sig): 11361425

file #138: bad zipfile offset (local header sig): 11361765

file #139: bad zipfile offset (local header sig): 11362097

file #140: bad zipfile offset (local header sig): 11362438

file #141: bad zipfile offset (local header sig): 11362778

file #142: bad zipfile offset (local header sig): 11363139

file #143: bad zipfile offset (local header sig): 11363481

file #144: bad zipfile offset (local header sig): 11363822

file #145: bad zipfile offset (local header sig): 11364841

file #146: bad zipfile offset (local header sig): 11364927

file #147: bad zipfile offset (local header sig): 11365704

file #148: bad zipfile offset (local header sig): 11366374

file #149: bad zipfile offset (local header sig): 11367583

file #150: bad zipfile offset (local header sig): 11368233

file #151: bad zipfile offset (local header sig): 11368788

file #152: bad zipfile offset (local header sig): 11368933

file #153: bad zipfile offset (local header sig): 11369008

file #154: bad zipfile offset (local header sig): 11370491

file #155: bad zipfile offset (local header sig): 11370572

file #156: bad zipfile offset (local header sig): 11371630

file #157: bad zipfile offset (local header sig): 11372140

file #158: bad zipfile offset (local header sig): 11372681

file #159: bad zipfile offset (local header sig): 11372753

file #160: bad zipfile offset (local header sig): 11374974

file #161: bad zipfile offset (local header sig): 11375051

file #162: bad zipfile offset (local header sig): 11396654

file #163: bad zipfile offset (local header sig): 11397022

file #164: bad zipfile offset (local header sig): 11397896

file #165: bad zipfile offset (local header sig): 11397973

file #166: bad zipfile offset (local header sig): 11399780

file #167: bad zipfile offset (local header sig): 11401754

file #168: bad zipfile offset (local header sig): 11403699

file #169: bad zipfile offset (local header sig): 11405499

file #170: bad zipfile offset (local header sig): 11407269

file #171: bad zipfile offset (local header sig): 11409180

file #172: bad zipfile offset (local header sig): 11410870

file #173: bad zipfile offset (local header sig): 11412754

file #174: bad zipfile offset (local header sig): 11414708

file #175: bad zipfile offset (local header sig): 11416643

file #176: bad zipfile offset (local header sig): 11418438

file #177: bad zipfile offset (local header sig): 11420173

file #178: bad zipfile offset (local header sig): 11422229

file #179: bad zipfile offset (local header sig): 11424006

file #180: bad zipfile offset (local header sig): 11425850

file #181: bad zipfile offset (local header sig): 11427708

file #182: bad zipfile offset (local header sig): 11429476

file #183: bad zipfile offset (local header sig): 11431676

file #184: bad zipfile offset (local header sig): 11433467

file #185: bad zipfile offset (local header sig): 11435423

file #186: bad zipfile offset (local header sig): 11435916

file #187: bad zipfile offset (local header sig): 11436681

file #188: bad zipfile offset (local header sig): 11437367

file #189: bad zipfile offset (local header sig): 11437509

file #190: bad zipfile offset (local header sig): 11437578

file #191: bad zipfile offset (local header sig): 11437816

file #192: bad zipfile offset (local header sig): 11437891

file #193: bad zipfile offset (local header sig): 11438091

file #194: bad zipfile offset (local header sig): 11438292

file #195: bad zipfile offset (local header sig): 11438500

file #196: bad zipfile offset (local header sig): 11438716

file #197: bad zipfile offset (local header sig): 11438934

file #198: bad zipfile offset (local header sig): 11439007

file #199: bad zipfile offset (local header sig): 11439087

file #200: bad zipfile offset (local header sig): 11440272

file #201: bad zipfile offset (local header sig): 11443327

file #202: bad zipfile offset (local header sig): 11447089

file #203: bad zipfile offset (local header sig): 11452922

file #204: bad zipfile offset (local header sig): 11454376

file #205: bad zipfile offset (local header sig): 11456598

file #206: bad zipfile offset (local header sig): 11458195

file #207: bad zipfile offset (local header sig): 11459792

file #208: bad zipfile offset (local header sig): 11461745

file #209: bad zipfile offset (local header sig): 11462786

file #210: bad zipfile offset (local header sig): 11463471

file #211: bad zipfile offset (local header sig): 11467348

file #212: bad zipfile offset (local header sig): 11468508

file #213: bad zipfile offset (local header sig): 11469622

file #214: bad zipfile offset (local header sig): 11471886

file #215: bad zipfile offset (local header sig): 11477192

file #216: bad zipfile offset (local header sig): 11480717

file #217: bad zipfile offset (local header sig): 11482332

file #218: bad zipfile offset (local header sig): 11484378

file #219: bad zipfile offset (local header sig): 11493352

file #220: bad zipfile offset (local header sig): 11495846

file #221: bad zipfile offset (local header sig): 11496610

file #222: bad zipfile offset (local header sig): 11501708

file #223: bad zipfile offset (local header sig): 11507059

file #224: bad zipfile offset (local header sig): 11514242

file #225: bad zipfile offset (local header sig): 11519948

file #226: bad zipfile offset (local header sig): 11525651

file #227: bad zipfile offset (local header sig): 11531860

file #228: bad zipfile offset (local header sig): 11535284

file #229: bad zipfile offset (local header sig): 11538631

file #230: bad zipfile offset (local header sig): 11543111

file #231: bad zipfile offset (local header sig): 11548213

file #232: bad zipfile offset (local header sig): 11549893

file #233: bad zipfile offset (local header sig): 11562419

file #234: bad zipfile offset (local header sig): 11565857

file #235: bad zipfile offset (local header sig): 11566525

file #236: bad zipfile offset (local header sig): 11567510

file #237: bad zipfile offset (local header sig): 11570282

file #238: bad zipfile offset (local header sig): 11571430

file #239: bad zipfile offset (local header sig): 11573695

file #240: bad zipfile offset (local header sig): 11575373

file #241: bad zipfile offset (local header sig): 11577381

file #242: bad zipfile offset (local header sig): 11579159

file #243: bad zipfile offset (local header sig): 11583777

file #244: bad zipfile offset (local header sig): 11586229

file #245: bad zipfile offset (local header sig): 11587327

file #246: bad zipfile offset (local header sig): 11590224

file #247: bad zipfile offset (local header sig): 11592327

file #248: bad zipfile offset (local header sig): 11593745

file #249: bad zipfile offset (local header sig): 11596455

file #250: bad zipfile offset (local header sig): 11597938

file #251: bad zipfile offset (local header sig): 11598624

file #252: bad zipfile offset (local header sig): 11600337

file #253: bad zipfile offset (local header sig): 11602056

file #254: bad zipfile offset (local header sig): 11603156

file #255: bad zipfile offset (local header sig): 11604972

file #256: bad zipfile offset (local header sig): 11607134

file #257: bad zipfile offset (local header sig): 11610950

file #258: bad zipfile offset (local header sig): 11611505

file #259: bad zipfile offset (local header sig): 11615307

file #260: bad zipfile offset (local header sig): 11628570

file #261: bad zipfile offset (local header sig): 11643154

file #262: bad zipfile offset (local header sig): 11657726

file #263: bad zipfile offset (local header sig): 11672470

file #264: bad zipfile offset (local header sig): 11684268

file #265: bad zipfile offset (local header sig): 11694948

file #266: bad zipfile offset (local header sig): 11706096

file #267: bad zipfile offset (local header sig): 11712124

file #268: bad zipfile offset (local header sig): 11712767

file #269: bad zipfile offset (local header sig): 11715794

file #270: bad zipfile offset (local header sig): 11722995

file #271: bad zipfile offset (local header sig): 11734247

file #272: bad zipfile offset (local header sig): 11738416

file #273: bad zipfile offset (local header sig): 11744533

file #274: bad zipfile offset (local header sig): 11751092

file #275: bad zipfile offset (local header sig): 11757149

file #276: bad zipfile offset (local header sig): 11762472

file #277: bad zipfile offset (local header sig): 11767542

file #278: bad zipfile offset (local header sig): 11770599

file #279: bad zipfile offset (local header sig): 11778552

file #280: bad zipfile offset (local header sig): 11787315

file #281: bad zipfile offset (local header sig): 11795303

file #282: bad zipfile offset (local header sig): 11800905

file #283: bad zipfile offset (local header sig): 11808035

file #284: bad zipfile offset (local header sig): 11809761

file #285: bad zipfile offset (local header sig): 11814730

file #286: bad zipfile offset (local header sig): 11822919

file #287: bad zipfile offset (local header sig): 11826875

file #288: bad zipfile offset (local header sig): 11830067

file #289: bad zipfile offset (local header sig): 11833749

file #290: bad zipfile offset (local header sig): 11835483

file #291: bad zipfile offset (local header sig): 11836815

file #292: bad zipfile offset (local header sig): 11839519

file #293: bad zipfile offset (local header sig): 11840526

file #294: bad zipfile offset (local header sig): 11841627

file #295: bad zipfile offset (local header sig): 11845013

file #296: bad zipfile offset (local header sig): 11846232

file #297: bad zipfile offset (local header sig): 11847239

file #298: bad zipfile offset (local header sig): 11847357

file #299: bad zipfile offset (local header sig): 11849449

file #300: bad zipfile offset (local header sig): 11849682

file #301: bad zipfile offset (local header sig): 11849763

file #302: bad zipfile offset (local header sig): 11849854

file #303: bad zipfile offset (local header sig): 11850044

file #304: bad zipfile offset (local header sig): 11857526

file #305: bad zipfile offset (local header sig): 11857615

file #306: bad zipfile offset (local header sig): 11857711

file #307: bad zipfile offset (local header sig): 11857844

file #308: bad zipfile offset (local header sig): 11858110

file #309: bad zipfile offset (local header sig): 11858518

file #310: bad zipfile offset (local header sig): 11858926

file #311: bad zipfile offset (local header sig): 11859313

file #312: bad zipfile offset (local header sig): 11859686

file #313: bad zipfile offset (local header sig): 11860090

file #314: bad zipfile offset (local header sig): 11860500

file #315: bad zipfile offset (local header sig): 11860823

file #316: bad zipfile offset (local header sig): 11861193

file #317: bad zipfile offset (local header sig): 11861596

file #318: bad zipfile offset (local header sig): 11862013

file #319: bad zipfile offset (local header sig): 11862416

file #320: bad zipfile offset (local header sig): 11862804

file #321: bad zipfile offset (local header sig): 11863189

file #322: bad zipfile offset (local header sig): 11864026

file #323: bad zipfile offset (local header sig): 11864112

file #324: bad zipfile offset (local header sig): 11876768

file #325: bad zipfile offset (local header sig): 11878303

file #326: bad zipfile offset (local header sig): 11878388

file #327: bad zipfile offset (local header sig): 11880951

file #328: bad zipfile offset (local header sig): 11881043

file #329: bad zipfile offset (local header sig): 11937650

file #330: bad zipfile offset (local header sig): 11937751

file #331: bad zipfile offset (local header sig): 11938029

file #332: bad zipfile offset (local header sig): 11938307

file #333: bad zipfile offset (local header sig): 11938577

file #334: bad zipfile offset (local header sig): 11938847

file #335: bad zipfile offset (local header sig): 11939117

file #336: bad zipfile offset (local header sig): 11939384

file #337: bad zipfile offset (local header sig): 11939659

file #338: bad zipfile offset (local header sig): 11939934

file #339: bad zipfile offset (local header sig): 11940222

file #340: bad zipfile offset (local header sig): 11940489

file #341: bad zipfile offset (local header sig): 11940759

file #342: bad zipfile offset (local header sig): 11941049

file #343: bad zipfile offset (local header sig): 11941324

file #344: bad zipfile offset (local header sig): 11941589

file #345: bad zipfile offset (local header sig): 11941858

file #346: bad zipfile offset (local header sig): 11942126

file #347: bad zipfile offset (local header sig): 11942398

file #348: bad zipfile offset (local header sig): 11942676

file #349: bad zipfile offset (local header sig): 11942952

file #350: bad zipfile offset (local header sig): 11943225

file #351: bad zipfile offset (local header sig): 11943504

file #352: bad zipfile offset (local header sig): 11943605

file #353: bad zipfile offset (local header sig): 11944229

file #354: bad zipfile offset (local header sig): 11945500

file #355: bad zipfile offset (local header sig): 11947194

file #356: bad zipfile offset (local header sig): 11948493

file #357: bad zipfile offset (local header sig): 11949459

file #358: bad zipfile offset (local header sig): 11950730

file #359: bad zipfile offset (local header sig): 11951814

file #360: bad zipfile offset (local header sig): 11952573

file #361: bad zipfile offset (local header sig): 11954336

file #362: bad zipfile offset (local header sig): 11956025

file #363: bad zipfile offset (local header sig): 11957647

file #364: bad zipfile offset (local header sig): 11961582

file #365: bad zipfile offset (local header sig): 11962289

file #366: bad zipfile offset (local header sig): 11963713

file #367: bad zipfile offset (local header sig): 11965169

file #368: bad zipfile offset (local header sig): 11965439

file #369: bad zipfile offset (local header sig): 11966101

file #370: bad zipfile offset (local header sig): 11967279

file #371: bad zipfile offset (local header sig): 11967968

file #372: bad zipfile offset (local header sig): 11971069

file #373: bad zipfile offset (local header sig): 11971171

file #374: bad zipfile offset (local header sig): 11971533

file #375: bad zipfile offset (local header sig): 11971820

file #376: bad zipfile offset (local header sig): 11971918

file #377: bad zipfile offset (local header sig): 11973330

file #378: bad zipfile offset (local header sig): 11973985

file #379: bad zipfile offset (local header sig): 11975176

file #380: bad zipfile offset (local header sig): 11976348

file #381: bad zipfile offset (local header sig): 11977126

file #382: bad zipfile offset (local header sig): 11977740

file #383: bad zipfile offset (local header sig): 11978364

file #384: bad zipfile offset (local header sig): 11978704

file #385: bad zipfile offset (local header sig): 11987598

file #386: bad zipfile offset (local header sig): 11987691

file #387: bad zipfile offset (local header sig): 11987917

file #388: bad zipfile offset (local header sig): 11988147

file #389: bad zipfile offset (local header sig): 11988376

file #390: bad zipfile offset (local header sig): 11988601

file #391: bad zipfile offset (local header sig): 11988831

file #392: bad zipfile offset (local header sig): 11989063

file #393: bad zipfile offset (local header sig): 11989287

file #394: bad zipfile offset (local header sig): 11989511

file #395: bad zipfile offset (local header sig): 11989739

file #396: bad zipfile offset (local header sig): 11989969

file #397: bad zipfile offset (local header sig): 11990194

file #398: bad zipfile offset (local header sig): 11990423

file #399: bad zipfile offset (local header sig): 11990656

file #400: bad zipfile offset (local header sig): 11990882

file #401: bad zipfile offset (local header sig): 11991108

file #402: bad zipfile offset (local header sig): 11991333

file #403: bad zipfile offset (local header sig): 11991556

file #404: bad zipfile offset (local header sig): 11991788

file #405: bad zipfile offset (local header sig): 11992017

file #406: bad zipfile offset (local header sig): 11992245

file #407: bad zipfile offset (local header sig): 11992337

file #408: bad zipfile offset (local header sig): 11992433

file #409: bad zipfile offset (local header sig): 11993065

file #410: bad zipfile offset (local header sig): 11993691

file #411: bad zipfile offset (local header sig): 11994336

file #412: bad zipfile offset (local header sig): 11994470

file #413: bad zipfile offset (local header sig): 11994604

file #414: bad zipfile offset (local header sig): 11994737

file #415: bad zipfile offset (local header sig): 11994863

file #416: bad zipfile offset (local header sig): 11995487

file #417: bad zipfile offset (local header sig): 11995617

file #418: bad zipfile offset (local header sig): 11995969

file #419: bad zipfile offset (local header sig): 11996592

file #420: bad zipfile offset (local header sig): 11997224

file #421: bad zipfile offset (local header sig): 11997325

file #422: bad zipfile offset (local header sig): 11998090

file #423: bad zipfile offset (local header sig): 11998763

file #424: bad zipfile offset (local header sig): 11999375

file #425: bad zipfile offset (local header sig): 11999476

file #426: bad zipfile offset (local header sig): 12000389

file #427: bad zipfile offset (local header sig): 12001102

file #428: bad zipfile offset (local header sig): 12001857

file #429: bad zipfile offset (local header sig): 12002616

file #430: bad zipfile offset (local header sig): 12003281

file #431: bad zipfile offset (local header sig): 12003919

file #432: bad zipfile offset (local header sig): 12004539

file #433: bad zipfile offset (local header sig): 12005206

file #434: bad zipfile offset (local header sig): 12005345

file #435: bad zipfile offset (local header sig): 12005975

file #436: bad zipfile offset (local header sig): 12006599

file #437: bad zipfile offset (local header sig): 12007223

file #438: bad zipfile offset (local header sig): 12007969

file #439: bad zipfile offset (local header sig): 12008107

file #440: bad zipfile offset (local header sig): 12008242

file #441: bad zipfile offset (local header sig): 12008868

file #442: bad zipfile offset (local header sig): 12009497

file #443: bad zipfile offset (local header sig): 12010114

file #444: bad zipfile offset (local header sig): 12010227

file #445: bad zipfile offset (local header sig): 12011941

file #446: bad zipfile offset (local header sig): 12012216

file #447: bad zipfile offset (local header sig): 12017895

file #448: bad zipfile offset (local header sig): 12018012

file #449: bad zipfile offset (local header sig): 12018640

file #450: bad zipfile offset (local header sig): 12018758

file #451: bad zipfile offset (local header sig): 12019453

file #452: bad zipfile offset (local header sig): 12019562

file #453: bad zipfile offset (local header sig): 12020182

file #454: bad zipfile offset (local header sig): 12020283

file #455: bad zipfile offset (local header sig): 12020912

file #456: bad zipfile offset (local header sig): 12021010

file #457: bad zipfile offset (local header sig): 12021629

file #458: bad zipfile offset (local header sig): 12022248

file #459: bad zipfile offset (local header sig): 12023019

file #460: bad zipfile offset (local header sig): 12023641

file #461: bad zipfile offset (local header sig): 12024277

file #462: bad zipfile offset (local header sig): 12024907

file #463: bad zipfile offset (local header sig): 12025529

file #464: bad zipfile offset (local header sig): 12026151

file #465: bad zipfile offset (local header sig): 12026787

file #466: bad zipfile offset (local header sig): 12027405

file #467: bad zipfile offset (local header sig): 12028044

file #468: bad zipfile offset (local header sig): 12028396

file #469: bad zipfile offset (local header sig): 12031140

file #470: bad zipfile offset (local header sig): 12032263

file #471: bad zipfile offset (local header sig): 12032875

file #472: bad zipfile offset (local header sig): 12033502

file #473: bad zipfile offset (local header sig): 12033767

file #474: bad zipfile offset (local header sig): 12034395

file #475: bad zipfile offset (local header sig): 12035035

file #476: bad zipfile offset (local header sig): 12035670

file #477: bad zipfile offset (local header sig): 12036309

file #478: bad zipfile offset (local header sig): 12036938

file #479: bad zipfile offset (local header sig): 12037556

file #480: bad zipfile offset (local header sig): 12038176

file #481: bad zipfile offset (local header sig): 12038814

file #482: bad zipfile offset (local header sig): 12039479

file #483: bad zipfile offset (local header sig): 12040102

file #484: bad zipfile offset (local header sig): 12040738

file #485: bad zipfile offset (local header sig): 12042334

file #486: bad zipfile offset (local header sig): 12042600

file #487: bad zipfile offset (local header sig): 12043240

file #488: bad zipfile offset (local header sig): 12043876

file #489: bad zipfile offset (local header sig): 12046457

file #490: bad zipfile offset (local header sig): 12046593

file #491: bad zipfile offset (local header sig): 12047199

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 92 dari 151
FILE-INI          : part_092_dari_151.md
KATA-GLOBAL       : #376,946 s.d. #381,537 dari 650,101 kata
SHA256-ISI        : 5251116bb5a6
ID-KELUAR         : [BATAS-092]  --> cocokkan dengan ID-MASUK di awal part_093_dari_151.md
BERLANJUT-KE      : part_093_dari_151.md (dimulai di kata global #381,538)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... zipfile offset (local header sig): 12046593 file #491: bad zipfile offset (local header sig): 12047199"
AWAL-BAGIAN-BARU  : "file #492: bad zipfile offset (local header sig): 12047844 file #493: bad zipfile offset (local ..."
=============================================================== -->
