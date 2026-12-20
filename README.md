# Toaster Pit v0.9.10

A Mr. Toasty slot-machine roguelike. You're in the basement for a therapy session, and you owe crumbs to the Breadlord. Pull the cursed 3×5 Toaster Slot, buy charms from the vending fridge, and pay each deadline — or get burnt.

Open `index.html` in desktop Chrome, or on a phone. The animated wall art needs http(s) (the live site, or `python3 -m http.server` in this folder); opened from file:// the frames fall back to Coty's built-in stills. Mouse, keyboard, and touch all work.

Rebuild after editing `src/` or `vendor/`:

    python3 build.py

CloverPit is a gameplay-loop reference only. Every name, symbol, charm, and line is original. This is not real-money gambling.

## v0.9.10 — 6 more wall pieces (Dec 20 animation pack)

The Dec 20 animation pack adds 8 GIFs (all by outside artists), compressed to about 0.27 MiB of WebP sheets at 160px cells / 16 frames / quality 40. Coty's permission, relayed by Skullz Game Studio (quoted): "Yes, I have permission to use all 8 in the games". They went through the same pipeline as ids g442-g449, and every piece was screened by title, metadata and sampled frames. 6 are shown, credited to their artists from the pack metadata, Added 2026-12-20, tagged NEW, and hung first in rotation: g442 "_input" (p0ng); g443 "more_than this (being)" (p0ng); g445 "Dystopia" (causasui.eth); g446 "Acid Overtime" (Restless-M); g447 "Freedom Within Pain" (Restless-M); g449 "Lucky 7's" (AnG3L).

2 are held back (they stay in the local sheets and in CREDITS, marked not shown): g444 "Crown Grung3" (real brand: Campbell's soup can with the Campbell's script logo); g448 "Hope in the Chaos" (religious / angel imagery: winged classical angel statue).

All older wall art titles are unchanged. All previously held pieces (g332, g389, g394-g397, g401, g404, g407, g409-g416 and the rest) stay out. Nothing was deleted: /v0.9.3/ through /v0.9.9/ stay alongside /v0.9.10/.

## v0.9.9 — 33 more wall pieces (Dec 19 animation pack)

The Dec 19 animation pack adds 45 pieces (38 GIFs and 7 MP4s, all by outside artists), compressed to about 1.52 MiB of WebP sheets at 160px cells / 16 frames / quality 40. Coty's permission, relayed by Skullz Game Studio (quoted): "Yes, I have permission to use all 37 in the games". They went through the same pipeline as ids g397-g441, and every piece was screened by title, metadata and sampled frames. Before release Coty asked to hold one more piece (relayed quote): "Hold it — ship 36 pieces (361 total) and tell the other games to hold it too". 33 are shown, credited to their artists from the pack metadata, Added 2026-12-19, tagged NEW, and hung first in rotation: g398 "The Bidders" (imposterEXE); g399 "error_404" (Velvet); g400 "NEAR CONSTRUCT X" (emxart.eth); g402 "I'M BACK BABY" (RED REAPER); g403 "BLAZING REAPER" (RED REAPER); g405 "NEON REAPER" (RED REAPER); g406 "PANIC REAPER" (RED REAPER); g408 "ded skull" (ded bid en); g417 "LAB" (SoLjinN); g418 "LOOMING" (SoLjinN); g419 "beyond_being" (p0ng); g420 "early_influencers" (p0ng); g421 "Future Prophecy" (Obliquehead); g422 "GLITCHTIZEN #86" (grims.eth); g423 "GLITCHTIZEN #87" (grims.eth); g424 "GLITCHTIZEN #88" (grims.eth); g425 "GLITCHTIZEN #89" (grims.eth); g426 "GLITCHTIZEN #90" (grims.eth); g427 "GRIFTELATO" (killstrike.eth); g428 "Eternal Voyage" (Ken Matsumura); g429 "Back to Work" (Obliquehead); g430 "ROT $$$" (Obliquehead); g431 "B4A4A4A4N_@" (Revolue); g432 "Very Merry Xmas to The Near and The Dear Ones, The Old and The Young, Let's Hope It's a Good One Without Any Fear" (Grims); g433 "rektguy #6186" (rektsafe.eth); g434 "REQUIEM (428)" (scamart.eth); g435 "REQUIEM (429)" (scamart.eth); g436 "REQUIEM (430)" (scamart.eth); g437 "REQUIEM (431)" (scamart.eth); g438 "Become a meme" (arlekin-julia.eth); g439 "Just Existing" (AnG3L); g440 "feed the birds" (awhurst.eth); g441 "REAPER THROUGH THE LAYERS" (RED REAPER).

12 are held back (they stay in the local sheets and in CREDITS, marked not shown): the 8 Dies Irae pieces flagged EXCLUDE in the pack, 3 held by our content rule, and g401 held at Coty's request: g397 "Inferna" (hell title ('Inferna'); pack note: title suggests hell); g401 "PEPE.EXE ASCENSION PROTOCOL X" (held by Coty (relayed quote: "Hold it"), winged hooded Pepe figure; pack id gif-ee-exe-a-ceisloi-rotocol-x); g404 "HALLOW REAPER" (religious / saint-icon imagery (hooded skull with a spiked halo, saint-icon style); pack note); g407 "WIND REAPER" (religious / saint-icon imagery (radiant spiked halo behind a hooded skull)); g409 "breaking bread, breaking even" (religious / Dies Irae imagery (religious-painting style, finance wording); pack content_flag EXCLUDE); g410 "margin call at the ball" (religious / Dies Irae imagery (old-master ball scene, finance wording); pack content_flag EXCLUDE); g411 "saint satoshi, the faceless" (religious (saint) title and Dies Irae imagery ('saint satoshi, the faceless'); pack content_flag EXCLUDE); g412 "the airdrop wedding feast" (religious / Dies Irae imagery (Wedding at Cana style feast, crypto wording); pack content_flag EXCLUDE); g413 "the alchemist of the mint" (religious / Dies Irae imagery (religious/alchemical painting style); pack content_flag EXCLUDE); g414 "the fortune teller of the ball" (religious / Dies Irae imagery (old-master painting style); pack content_flag EXCLUDE); g415 "the oracle automaton" (religious / Dies Irae imagery (religious-painting style); pack content_flag EXCLUDE); g416 "who sold the top" (religious / Dies Irae imagery (Last Supper composition, crypto wording); pack content_flag EXCLUDE).

All older wall art titles are unchanged. The 8 Dies Irae pieces and all previously held pieces (g332, g389, g394-g396 and the rest) stay out. Nothing was deleted: /v0.9.3/ through /v0.9.8/ stay alongside /v0.9.9/.

## v0.9.8 — sideways charm and frame overlap

Coty approved (relayed quote): "Yes, fix the sideways charm and frame overlap." On a phone held sideways (844x390), the charm strip across the top sat on top of the wall frames' tap areas, so tapping those frames opened a charm card instead. When the strip would touch a frame, the charms now move into a 44 px grid in the free margin on the right, beside the frames. Charms stay 44x44, the two-column 48 px sideways menu stays, and the 390x844 and 360x640 layouts are unchanged. Wall art titles are unchanged. Nothing was deleted: /v0.9.3/ through /v0.9.7/ stay alongside /v0.9.8/.

## v0.9.7 — bigger phone tap targets

Coty approved (quoted): "Make the Toaster Pit phone tap targets bigger" and "Keep all the Toaster Pit wall art titles as they are". No wall art titles were changed.

- Charm strip with many charms on a narrow phone: it now wraps into two rows (8 + the rest) when one row would squeeze the taps under 44 px. Each charm gets a tap slot about 44 px wide (47x44 at 390x844, 44x32 at 360x640). On short phones such as 360x640 the rows shorten (never below 32 px) so the strip stays above the machine's TV tap area.
- In-game menu on a phone held sideways (844x390): the seven rows are laid out in two columns of 48 px tall buttons, so CLOSE and every other row stay on screen and are full size.

Nothing was deleted: /v0.9.3/ through /v0.9.6/ stay alongside /v0.9.7/.

## v0.9.6 — landscape menu fix

One small polish fix from the v0.9.5 polish pass. On a phone held sideways (844x390), the in-game menu has seven rows including RESTART RUN, and CLOSE was pushed below the bottom edge so it could not be tapped. The menu now shrinks its row height and gap only when it would not fit, so every row, including CLOSE, stays on screen. Nothing was deleted: /v0.9.3/, /v0.9.4/ and /v0.9.5/ stay alongside /v0.9.6/.

## v0.9.5 — polish pass

Coty asked for a polish pass (Dec 14). Played the full flow on a phone viewport (title, menus, tools, info cards, shop, charms, deadline, PAID, a late deadline 11 with six-digit numbers, BURNT, retry, menu restart) plus a node fuzz of the rules (1,800 random runs: no NaN, no negatives, no softlocks). Two small fixes, no new features:

- The vending fridge header (`LOOSE / BANK / DEBT`) ran off the right edge of the panel on phones once the numbers reached six or seven digits (late deadlines). It now drops to the small text size only when it would not fit.
- With nine or more charms owned on a phone, the charm strip ran off both screen edges and the outer icons could not be tapped. The strip now tightens its icon size and spacing only when it would overflow, so every charm stays on-screen and tappable.

Nothing was deleted: /v0.9.3/ and /v0.9.4/ stay alongside /v0.9.5/.

## v0.9.4 — show both Violet Dead Angels

Coty approved at 10:38 AM ET on Dec 14 (quoted): "Show both Violet Dead Angels in Toaster Pit". g386 "Violet Dead Angel 03" and g387 "Violet Dead Angel 04" (Coty's own Dead Signal Skullz, credited "Art by Coty Lake", Added 2026-12-14, tagged NEW and placed with the other Dec 14 own pieces) are no longer held back. 322 of 396 pieces are now in rotation. g332 DEAD CHANNEL ANGEL stays held back, as do the four Dec 14 pieces Coty asked to leave out (g389, g394, g395, g396). The old v0.9.2 snapshot is gone, so /v0.9.3/ and /v0.9.4/ remain.

## v0.9.3 — 11 more wall pieces (Dec 14 pack)

Coty added 17 pieces (Dec 14 pack: 6 GIFs and 11 MP4s, ~524 MB source, compressed to about 0.55 MiB of WebP sheets at 160px cells / 16 frames / quality 40) and confirmed at 9:10 AM ET on Dec 14 that he has permission from Kavimaz, killstrike.eth, Arctic and arlekin-julia.eth. This is the first pack with MP4 pieces: `tools/make_gifwall.py` now samples 16 evenly spaced frames across the loop with ffmpeg. They went through the same pipeline as ids g380-g396 and the same stricter content rule, and every frame was screened. 11 are shown: six of Coty's Dead Signal Skullz (g380 Cyan Crown 02, g381 Cyan Crown 03, g382 Infrared Mohawk 03, g383 Lagoon Half-Life 02, g384 Poison Pyrite 01, g385 Poison Pyrite 02, credited "Art by Coty Lake" and leading the own-art frames), g388 "Synthesis" (arlekin-julia.eth), g390 "Thread by thread" (Arctic), g391 "GRIFTELATO" (killstrike.eth), g392 "Overactive Imagination" (Kavimaz) and g393 "Data Replacement Bliss" (Kavimaz). The Dec 14 pieces are tagged NEW and hang first.

6 are held back (they stay in the local sheets and in CREDITS, marked not shown): the four pieces Coty asked to leave out, g389 "saint jerome and the cold wallet", g394 "Surreal Milkshake #2", g395 "KyOne #762. Back to the Front" and g396 "The last recital - Skull of Luci", plus two of Coty's own, g386 and g387 "Violet Dead Angel 03/04" (winged skulls with an Angel title, held on the same call as g332). Ownership note (history only): GLITCHED SKULLZ #035, #039, #043 and #080 were transferred out of Coty's wallet between Dec 12 and Dec 14 (with #064, #012, #028, #076, #094, #011, #027, #087, #002, #008, #037 and #092, already noted, and the nine WEThBandits sold). They stay on the wall as his art, credited "Art by Coty Lake", with no in-game text saying he still holds those tokens. The old v0.9.1 snapshot is gone, so /v0.9.2/ and /v0.9.3/ remain.

## v0.9.2 — 29 more wall pieces (Dec 11 pack)

Coty added 56 NFT GIFs (Dec 11 pack, compressed to about 2.1 MiB of WebP sheets at 160px cells / 16 frames / quality 40) and confirmed at 4:39 PM ET on Dec 11 (relayed by Skullz Game Studio) that he has permission from all of the artists. They went through the same pipeline as ids g324-g379 and the same stricter content rule. Every frame was screened, and 29 are shown. Thirteen of the 56 are Coty's own art (GLITCHED SKULLZ #035, #039, #043, #080 and nine Dead Channel Skullz), credited "Art by Coty Lake"; twelve are shown, and they lead the own-art frames of the first hang. The other 17 shown pieces: g339 "Bombadil - Signature" (Tezos Art Collective, Bombadil); g341 "ODD"; g352 "g4t3"; g355 "Memento Mori" (resetnft.eth); g358 "Play to earn" (roccano); g359 "Rush hour" (roccano); g361 "leavemealone" (failure001.tez); g362 "Red Candle Moon" (failure001.tez); g363 "BECOMING NOBODY" (YJ); g365 "THE FIRST EMERGENCE" (YJ); g366 "Frenetic Impulse" (XYZ_Madness); g367 "Alphanumeric Blues." (grims.eth); g368 "Ancient Lighthouse" (Bombadil); g370 "Sadness" (Bombadil); g372 "Vitraya Ramunong" (failure001.tez); g375 "The Long Way Home"; g379 "w4rri0r". Artist names come from the pack, then objkt.com / token metadata / ENS, with the collection as the fallback.

27 are held back (they stay in the local sheets and in CREDITS, marked not shown). The 14 flagged in the pack (Dies Irae x6, plus innuendo, rude gesture, hell/Satan, drug and nudity pieces) are all held, and our rule held 13 more: g332 (winged angel), g337 (real brand slogan), g342 (Pac-Man-style sprites), g351 (cross and crown), g353 (partial nudity), g357 and g360 (Coca-Cola-style cans), g364 (hellfire "Netherworld"), g369 (smoking pipe), g371 (fry carton brand and wine), g373 (religious crown), g374 (Coca-Cola can, bank cards) and g376 (rifle). The Dec 11 pieces are tagged NEW and hang first, and the old v0.9.0 snapshot is gone, so /v0.9.1/ and /v0.9.2/ remain.

## v0.9.1 — 23 more wall pieces (Dec 7 pack)

Coty added 23 NFT GIFs (Dec 7 pack, ~399 MB source, compressed to about 0.69 MiB of WebP sheets at 160px cells / 16 frames / quality 40) and confirmed at 4:12 PM ET on Dec 7 that he has every artist's permission. They went through the same pipeline as ids g301–g323 and the same stricter content rule. Every frame was screened, and 13 are shown: g301 GLITCHED SKULLZ #014 (Coty's own art, credited "Art by Coty Lake"); g302 "Eclipse, Interrupted" (AFTER THE GATHERING; no published artist name, so credited to the collection); g303 "Stepping through the Keyhole" (BLACK OUT, by killstrike.eth); g304 "diamond", g305 "hourglass", g307 "rose" and g308 "saturn" (broken things, by SoLjinN); g310 "Falling Apart" (Depth of the soul, by arlekin-julia.eth); g312 "Two reflections. One consciousness. An endless universe between them." (Emotive Code, by Edward J); g318 "familiar theme" (open objkt, by SoLjinN); g319 "MINTKING" (OUT OF SYSTEM, by killstrike.eth); g320 "C¥฿ΞR LISA" (in-game title "CYBER LISA") and g321 "NEURAL OFFSET" (both Quantum Vortex, by SoLjinN). Ten are held back (kept locally and in CREDITS, marked not shown): g306 "nuclear" (broken things, by SoLjinN) for war/apocalypse-adjacent imagery (radiation trefoil on cooling towers, nuclear title); g309 "Believers" (Community, by itsnaastaaraan.eth) for a religious title; g311 "DESCENT" (DRK EVO; credited to the collection) for religious imagery (a winged skeletal angel above a worshipping crowd); g313 "amphetamine morning" (fake foil, by Custom Horror) for drugs (drug title, cannabis leaves and a joint); g314 "Apocalypse" (Fragmented Realities, by Bubblez) for its apocalypse title; g315 "Cigarette" (Fragmented Realities, by Bubblez) for smoking; g316 "Phobic mind" (Fragmented Realities, by Bubblez) for smoking imagery (a large lit cigarette on every frame); g317 "Cyber Armageddon" (Glitch; credited to the collection) for its apocalypse title and a real brand (a recognizable Tesla Cybertruck burning in every frame); g322 "Signal Lost" (Quantum Vortex, by SoLjinN) for war imagery (fighter jet, rifle-scope crosshair, explosion); g323 "SPECTRUM 04:20" (Quantum Vortex, by SoLjinN) for drugs/smoking (a lit joint, and 04:20 in the title). The newest pack leads: the first hang is all Dec 7 pieces, with Coty's GLITCHED SKULLZ #014 in the leading own-art frame and Dec 7 pieces in the other six frames. GLITCHED SKULLZ #008, #037 and #092 were transferred out of Coty's wallet (with #064, #012, #028, #076, #094, #011, #027, #087 and #002, already noted), and his nine WEThBandits were sold; the skulls stay on the wall as his art, credited "Art by Coty Lake", with no in-game text saying he still holds those tokens, and no WEThBandit pieces are on the wall. In rotation: 280 of 323 (43 held back).

## v0.9.0 — 3 more wall pieces (Dec 6 pack)

Coty added 3 NFT GIFs (Dec 6 pack, ~15.6 MB source, compressed to about 43 KB of WebP sheets at 160px cells / 16 frames / quality 40) and confirmed he has every artist's permission. They went through the same pipeline as ids g298–g300 and the same stricter content rule as v0.8.8/v0.8.9. Every frame was screened, and all three are shown: g298, the Code art rotating 3D Mr. Toasty name logo (in-game title "TOASTY"; Coty's branding, received by transfer, so it is credited to the collection rather than as Coty's own art); g299 "Performance" (Quantum Vortex, by SoLjinN), a glitched RGB-split skeleton — skull imagery only, not gore; and g300 "R O C K E T M A N_E1" (ROCKET MAN collection; no published artist name, so credited to the collection), an astronaut in a glittering suit. No real brand or ticker was visible in the frames. The newest pack leads: all three Dec 6 pieces are in the first hang, and Coty's newest own skulls (#002, #087, #092) still lead the own-art frames. GLITCHED SKULLZ #087 and #002 were transferred out of Coty's wallet (with #064, #012, #028, #076, #094, #011 and #027, already noted); they stay on the wall as his art, credited "Art by Coty Lake", with no in-game text saying he still holds those tokens. In rotation: 267 of 300 (the same 33 held back).

## v0.8.9 — hide older pieces that fail the stricter rule

Coty asked to hide the older wall pieces that would fail the stricter rule used for the Dec 5 pack, so this game matches the others. Twelve previously shown pieces are now held back (they stay in the local sheets and in CREDITS, marked not shown, so they can come back later): the six clown show works (g204 burning clown, g205 jester's seed, g206 pie rekt, g207 whale ringmaster, g215 bubble clown, g216 crash accordion, all by anzomez.eth) for real crypto price bars in the art; g184 meteor burger (akceditions, by lineofakc.eth) for a brand parody; g210 Energy for death (Glitch, by dadaist) for Red Bull branding; g228 DEGEN S0up (Genetix, by ObliqueHead) for a Campbell's/Warhol brand parody; g078 just keep your tez (Not, by failure001.tez) for a real crypto ticker in the title; g066 Nothing Gonna Change (Just Failed Fantasy, by failure001.tez) for a crucifixion; and g227 Living / Ending (FLECT, by causasui.eth) for an LED crucifixion form. Their collections drop out of MENU → WALL ART CREDITS when they have no remaining shown pieces (clown show is no longer listed). In rotation: 264 of 297 (33 held back).

## v0.8.8 — 47 more wall pieces (Dec 5 pack)

Coty added 47 NFT GIFs (Dec 5 pack, ~560 MB source, compressed to about 1.86 MiB of WebP sheets at 160px cells / 16 frames / quality 40 for this pack only, to keep the GitHub Pages site smaller) and confirmed he has every artist's permission. They went through the same pipeline as ids g251–g297. Every frame was screened. This pack also hides real crypto tickers or logos, real brands or logos, religious imagery, and war or political/censorship themes, to match the other games; older packs' visibility is unchanged. Eight are held back: g256 "BBB-08" (Born Bone Burgeon; credited to the collection) for religious imagery (Latin crosses around a skull, plus devil-horn motifs); g260 "do witchy things" (catswilleatyou open editions, by catswilleatyou (Matt Semke)) for a recognizable Tesla Cybertruck (real brand; the occult itself is mild); g262 "Repeal" (Dark Evolution, by SoLjinN) for a funerary angel statue; g270 "intextual 5" (INTEXTUAL, by tzdigi) for real crypto tickers in the art (USDT, PEPE, ETHtz, XTZ, kUSD, and others); g271 "THE SHIELD" (IT'S A JOURNEY, by INA VARE) for a political/censorship theme (a PRIVATE sign); g280 "RESURREXIT TERTIA DIE" (open objkt, by SoLjinN) for a Jesus figure; g282 "GIVE ME THE TEZO" (open objkt, by SoLjinN) for the Tezos symbol/ticker in the title; and g295 "Hopscotch of Hope" (The Happy Valley, by VYDRØ) for politics/war imagery (a child running hopscotch through a war-ruined city). Thirty-nine are shown, including three new GLITCHED SKULLZ (#002, #087, #092, Coty's own, credited to Coty Lake). Other credits: neon_truck, amber_heat, fractured_mind, hyper_saturation, and monochrome.grain (1/1 Collectors // NFI and NO FIXED IDENTITY, by cinziagabrielph.eth; neon_truck's pack CSV called it a gift from the NFI artist, so the ENS is used); Parasitic Twins (Kylodzi; flagged for a dollar bill in a skull's mouth, no real brand or ticker); black hole, cybernaut, and moon (broken things, by SoLjinN); REC (Chaotic World; credited to the collection); Last Sprout, Liar, Savor, and Stuck (Eerie, by Riza Jam); compute pain (fake foil editions, by Custom Horror); Extra B33r please (Genetix, by ObliqueHead; flagged for unlabeled beer bottles); banana bonanza (hic et nunc, by catswilleatyou (Matt Semke)); Chasing the Sun (Lost Tales, by Explainer Gallery and INA VARE); Breach Point Σ-447 (OBSERVATIONS, by Quantum Communications); CHROMATIC DRIFT, Glitchmas, and X_CØLLΛP$Ξ//S1GNΛL_LØST (open objkt, by SoLjinN; Glitchmas is flagged because its description has prayer wording, but the art is only a Christmas tree; CHROMATIC DRIFT's #200tez note is description-only); eight Quantum Vortex pieces by SoLjinN (cosmic radiation, Broken Node, JΞLΞK_4Z_4RNY3KØD84N, LØ∆D1NG_ΞRRØR, the KØZMIKUS piece, aura:distortion, when, and DEAD CHANNEL); You will be famous one day (REMIKZ, by remikz; flagged for a pile of dollar bills, no real brand); Local Weirdos (Remnance, by Care); Cosmic Explorer_12 (SAM, by SAM); THD_21 (THD, by Vesper); HOT ANON TRASH (TRASHART by INA VARE, by Ina Vare); and Human Emotions (Where are we?; credited to the collection). No artist name could be found for BBB-08, REC, or Human Emotions, so those are credited to the collection. GLITCHED SKULLZ #064, #012, #028, #076, #094, #011 and #027 were transferred out of Coty's wallet; they stay on the wall as his art, credited "Art by Coty Lake", with no in-game text saying he still holds those tokens. The newest pack leads: the first hang puts the three new skulls in the leading own-art frames and fills the other six with Dec 5 pieces. In rotation: 276 of 297 (21 held back).

## v0.8.7 — 39 more wall pieces (Dec 3 pack)

Coty added 39 NFT GIFs (Dec 3 pack, ~439 MB source, compressed to about 1.23 MiB of WebP sheets at 160px cells / 16 frames / quality 42 for this pack only, to keep the GitHub Pages site smaller) and says he has every artist's permission. They went through the same pipeline as ids g212–g250. Every frame was screened. Two are held back: g232 "ONESOMESHIT // ATH" (Genetix, by ObliqueHead) for profanity in the title, and g248 "Echoes of Innocence" (The Happy Valley, by VYDRØ) for politics/war imagery (a gas-masked figure in a ruined city with PEACE graffiti and rubble). Thirty-seven are shown, including three new GLITCHED SKULLZ (#008, #012, #076, Coty's own, credited to Coty Lake; #076 is flagged for a cigarette). Other credits: clown show bubble clown and crash accordion (anzomez.eth; flagged for a real crypto price bar); Vesper (CMP_23_I, GLC_01/13/20, Moon - GDV3x02, ENL-DRM, T_HEAD_BW_RND.GIF); Last cigarette (Dadaist; flagged for the cigarette); ETERNAL ERROR (pseudonym478.eth); six DRK pieces by SoLjinN (CLONE, INERTIA, BRAINSTORM, FORTUNE, ESCAPE, ALIEN); Bildrauschen (Ecore); Living / Ending and Birds of the Coming Storm (causasui.eth; Living / Ending is flagged as an LED crucifixion form); Genetix by ObliqueHead including DEGEN S0up (flagged as a Campbell's/Warhol brand parody, shown), Dissection 3.0 (flagged for the title; the art is abstract, not gore), IMMORTAL, Moth329, problem exe, PROCESSED WORLD, and Thinking <adapt or die> (flagged for "die" in the title); Nfts are not dead (dadaist); DELUSION UNBOUND (Cinzia Gabriel and Muriel London; flagged for a reaper holding a stylized anatomical heart); Weird Eye (ObliqueHead); Coded Red (frankiehigh.eth). No artist name could be found for ArCh1, I-GL1TCH3D (I-GL1TCH3D collection) or Together Alone (What We Burn), so those are credited to the collection. GLITCHED SKULLZ #094, #011 and #027 were transferred out of Coty's wallet; they stay on the wall as his art, credited "Art by Coty Lake", with no in-game text saying he still holds those tokens. The newest pack leads: the first hang puts the three new skulls in the leading own-art frames and fills the other six with Dec 3 pieces. In rotation: 237 of 250 (13 held back).

## v0.8.6 — 9 more wall pieces (Dec 2 pack)

Coty added 9 NFT GIFs (Dec 2 pack) and says he has every artist's permission. They went through the same pipeline as ids g203–g211. Every frame was screened. Three are held back: g211 "Fuck War Make Art" (Glitch, by dadaist) for profanity in the title, plus anti-war messaging; g209 "Dead soldier" (same artist) shows a skeleton in a military helmet holding a rifle; and g208 "Breakfast for some" (same artist) is a grenade on a picnic cloth, a violent pun. Six are shown: g203 GLITCHED SKULLZ #094 (Coty's own, credited to Coty Lake), the four clown show pieces (burning clown, jester's seed, pie rekt, whale ringmaster, credited to anzomez.eth from the contract-owner ENS lookup), and g210 "Energy for death" (Glitch, by dadaist), a Grim Reaper with a cart of energy drinks — flagged for the title and Reaper, but not gore or war. burning clown is flagged because the figure is wrapped in fire-colored glitch; it is not a gore depiction of a person burning. The newest pack leads: all six shown pieces are in the first hang, and Coty's new skull takes the first own-art frame. In rotation: 200 of 211 (11 held back).

## v0.8.5 — 6 more wall pieces (Dec 1 midday pack)

Coty added 6 more NFT GIFs (Dec 1 midday pack) and says he has every artist's permission. They went through the same pipeline as ids g197–g202. Every frame was screened, and all six are shown: g197 GLITCHED SKULLZ #028 (Coty's own, credited to Coty Lake), g198 "Wings of the Static Soul" (Chromatown), g199 "Rain of Fire" (Cityscape), g200 "quiere llorar, quiere llorar" (re:vacio, by mechsicko.eth), g201 "Skulls #3" (Skull) and g202 "TherapyToaster🔥" (Soul Flare). No artist name could be found for Chromatown, Cityscape, Skull or Soul Flare, so those are credited to the collection. The newest pack leads: all six are in the first hang, and Coty's new skull takes the first own-art frame. In rotation: 194 of 202 (the same 8 held back).

## v0.8.4 — 17 more wall pieces (Dec 1 pack)

Coty added 17 NFT GIFs (Dec 1 pack): four new GLITCHED SKULLZ of his own (#027, #037, #064, #081, ids g180–g183, credited to Coty Lake) and 13 pieces by other artists, who Coty says gave permission (g184–g196). They went through the same pipeline. Every frame was screened. Two are held back: g194 "Restricted Territory" (Threshold Protocols) shows "ARE YOU OVER 18? CONTENT WARNING: ADULT MATERIAL" age-gate text, and g196 "Endless return" (by arlekin-julia.eth) shows a nude figure. Credits: meteor burger (akceditions, by lineofakc.eth); 5 O'Clock and Under Construction (Cityscape, credited to the collection); Not in Control (Digital Art, credited to the collection); × BΛD × and ◤◢ MΞLTINԌ ◣◥ (DRK☠ΞVʘ, by SoLjinN); Despair. (Heathens., by Grims.); intextual ➊➐ (INTEXTUAL, by tzdigi); The Quiet Between Us (Just Failed Fantasy, by failure001.tez); Crimson Static Revenant (Pixeltopia, by XYZ_Madness); I don't want to be a good person (Unexpressed Fractality of Progress, by yoshiromare.eth). The newest pack leads: the first hang is all Dec 1 pieces, with Coty's four new skulls in the own-art frames. In rotation: 188 of 196 (8 held back).

## v0.8.3 — 6 more wall pieces

Coty added 6 more NFT GIFs (Nov 30 afternoon pack) and says he has every artist's permission. They went through the same pipeline as ids g174–g179, and all six passed the content check: g174 "⁜⚬ PʘISʘN ⚬⁜" (DRK☠ΞVʘ), g175 "r.p.c" (Not: L1), g176 "Saturnian Con_Fusion" (R3biRth), g177 and g178 "REQUIEM (426)" and "(427)" (REQUIEM, by scamart.eth), and g179 "Burning" (VELKAR). Where no artist name could be found, the piece is credited to its collection. The contract owner lookup also credits the 8 older REQUIEM pieces to scamart.eth. The newest pack leads, and all six are in the first hang. Collections are tagged NEW in MENU → WALL ART CREDITS. "Custom Horror" is now spelled the same way for g159 and g172, matching objkt.com. In rotation: 173 of 179 (the same 6 held back).

## v0.8.2 — 4 more wall pieces

Coty added 4 more NFT GIFs (Nov 30 midday pack) and says he has every artist's permission. They went through the same pipeline as ids g170–g173. Three are in rotation: g170 "illusions" (Bilen, credited to the collection), g171 "⊙ ΞSSΞNCΞ ⊙" (DRK☠ΞVʘ, by SoLjinN) and g172 "Noise" (hic et nunc, by CustomHorror). g173 "ROBOT COMPANION VIII" (i was your robot companion, by Grims. per objkt.com) is held back because it shows a knife held to the chest with blood (no-gore rule). The newest pack now leads: all three new pieces are in the first hang, then the Nov 30 pack, then the rest. In rotation: 167 of 173 (6 held back).

## v0.8.1 — 13 new wall pieces

Coty added 13 new NFT GIFs (Nov 30 pack) and confirmed he has every artist's permission. They went through the same pipeline (`tools/add_pack.py` → WebP sprite sheets, 192px cells) as ids g157–g169, about 1.1 MB in total. All 13 passed the content check. The first hang now fills five frames with the new pieces (around Coty's own four), and the rest of the new pieces lead the rotation. In MENU → WALL ART CREDITS their collections are tagged NEW. Artist lookups now also use token metadata and the ENS name of the contract owner on Ethereum (`tools/lookup_artists.py`), which named 4 of the new pieces' artists and 5 older ones (lineofakc.eth, futurecraft.eth, killstrike.eth, grims.eth). The credit card heading reads "NOW ON THE WALL / COTY LAKE". In rotation: 164 of 169 (the same 5 held back).

## v0.8.0 — animated NFT wall

Coty asked for his NFT GIFs on the Toaster Pit walls and said he has every artist's permission. Ten gallery frames on the back wall now play animated pieces from the Nov 29 GIF pack.

- **Frames:** 10 frames, 1.2 units wide (up from 1.05). The two v0.3 frames that sat behind the cabinet moved out to x=±6.75. The glowing lucky frame still picks one of the six central frames.
- **Art:** each GIF was downscaled once (`tools/make_gifwall.py`) to a WebP sprite sheet in `assets/gifwall/` (192px cells, up to 24 frames sampled across the whole loop, original timing kept). Total 156 sheets, about 11.6 MB. Raw GIFs never ship.
- **Loading:** sheets load lazily, one per frame plus the next two prefetched. Initial load is the 10 on the wall (about 0.8 MB on top of `index.html`). Old textures are freed on swap. Works on iOS Safari (plain WebP images, no video autoplay needed).
- **Rotation:** the first hang puts Coty's own art in the two centre frames plus two more. One frame swaps every 24 s and the whole wall rehangs every deadline, so the full rotation cycles through over a session or two.
- **Q low quality:** frames hold their first frame and stop the timed swaps (they still rehang per deadline).
- **Credits:** hover a frame (desktop) for a tooltip, or tap it for a credit card (title, collection, artist). Long-press on a phone opens the info card. MENU → WALL ART CREDITS lists every collection with its artists. The full per-piece list with links is in `assets/gifwall/CREDITS.md` and `CREDITS.csv`. Coty's GLITCHED SKULLZ and Mr. Toasty's Skullz are credited to Coty Lake. Tezos artist names come from objkt.com. Where the artist name isn't published in the data we have (Ethereum, Base and Solana pieces), the piece is credited to its collection.
- **Held back:** 74 of 396 are not shown (see `HIDE` in `tools/make_gifwall_data.py`): g073 and g081 (profanity in the art), g098 (drug and crude text), g049 and g050 (sexual titles), g173 (blood / knife-to-chest), g194 (adult-content age-gate text), g196 (nude figure), g208 (grenade / war imagery), g209 (skeleton soldier with a rifle), g211 (profanity in the title, plus anti-war messaging), g232 (profanity in the title), g248 (politics/war imagery), eight from the Dec 5 pack (g256 religious imagery, g260 Tesla brand, g262 funerary angel, g270 real crypto tickers, g271 political/censorship theme, g280 Jesus figure, g282 Tezos ticker/logo in the title, g295 war imagery), and twelve older pieces hidden in v0.8.9 to match the other games (g204/g205/g206/g207/g215/g216 clown show price bars, g184 meteor burger, g210 Red Bull, g228 DEGEN S0up, g078 tez in the title, g066 crucifixion, g227 LED crucifixion), and ten from the Dec 7 pack (g306 nuclear, g309 Believers religious title, g311 DESCENT winged angel, g313 amphetamine morning, g314 Apocalypse title, g315 Cigarette, g316 Phobic mind cigarette, g317 Cyber Armageddon title + Tesla Cybertruck, g322 Signal Lost war imagery, g323 SPECTRUM 04:20). Also held: 27 of the Dec 11 pack (g332, g337, g338, g340, g342-g351, g353, g354, g356, g357, g360, g364, g369, g371, g373, g374, g376-g378: the 14 pack-flagged pieces plus angel, brand, nudity, religious, smoking, hell and weapon imagery); and 4 of the Dec 14 pack (g389, g394, g395, g396: the four pieces Coty asked to leave out; g386 and g387, the two Violet Dead Angels, were shown from v0.9.4). Remove an id from `HIDE` to show it.
- **Tests:** `tests/v08_check.py` (20 checks, served over http).

## v0.7.0 — tap the machine

Coty asked for on-screen clickables with real purpose. Every one has a cost, a cooldown or limited uses, so you have to choose. Hover for a tooltip on desktop; tap to use and long-press for an info card on a phone (all hit areas are at least 44px).

- **Stickers (3 on the cabinet):** peel once per deadline, with new ones every deadline. Possible stickers: Gold Leaf, Jam Jar, Avo Smash and X Eyes (that symbol is 2x as likely next pull), Cooling Rack (Burnt Toast is 1/3 as likely), Hot Crust (next pull pays 1.5x), Extra Pop (+1 pull now) and Crumb Bomb (+6 crumbs into the tray).
- **Butter Dial:** tap to cycle through Off, Butter, Jam, Avocado, Golden and Toasty. The next pull spends 1 butter pat (2 for Golden or Toasty) to make that symbol 2.5x as likely. You start with 3 pats and get +2 each deadline; Butter Skull lines earn more. The Butter Knife charm adds +2 pats.
- **Smack plate:** a free hit after a pull, once per pull, 3 per session. There's a 55% chance one reel re-rolls, 25% nothing happens, and 20% a tile turns to Burnt Toast. The Triggered Button charm adds +1 smack.
- **Crumb tray:** gains +1 crumb a pull, plus 1 per paying line. Cash it in anytime for the pile plus a bonus of pile²/24. A Burn spills the whole tray. The Crumb Tray charm adds +1 crumb a pull.
- **Crumb Foam extinguisher:** 2 charges, refilled every deadline. Spraying it turns every Burnt Toast on the reels into Plain Toast and re-scores the pull. The Smoke Detector charm adds +1 charge.
- **Toasty TV:** double or nothing on the last pull's payout, a 50/50 bet, once per session. After a bet you can't smack or foam that pull.
- **Reel holds:** tap a reel to keep it for the next pull. You get 2 holds a session, with at most 2 reels held at once. The Pop-Up Timer charm adds +1 hold.
- **Skull NFT frames:** one frame glows each session. Tapping it gives +3 crumbs and makes Golden and Toasty Skulls 1.6x as likely next pull. The other frames just react when tapped.

The HUD shows a tools strip with butter, holds, smacks, foam, tray and what the next pull carries. The rules are in `src/21-tools.js` and the props are in `src/36-interact.js`. Shots are in `shots/v0.7/`.

## v0.6.3 — less glare

Coty asked for less light glare. Bloom strength 0.58→0.40, threshold 0.68→0.76, radius 0.62→0.48, bloom pulses ×0.85→×0.6; tone-mapping exposure 1.22→1.15; CRT lift 1.06→1.03. Lights, neon tubes, bezels, marquee, wall-paint glow and light shafts trimmed about 25–30%. Win and jackpot flashes softened (big win 0.4→0.28, jackpot 0.7→0.48, Scene jackpot 0.48→0.34) and the win-tile glow 0.72→0.5. Colors, neon outlines, locked camera, audio, VFX and touch controls are unchanged. Before/after shots are in `shots/v0.6.3/`.

## v0.6.2 — mobile and touch controls

Players reported broken mobile controls. A touch-emulated audit (375×667 and 390×844, portrait and landscape, 2–3× DPR) found tiny 16–24px buttons, taps hitting stale buttons, keyboard-only actions (quality, CRT, fridge, restart), no way to read charm or symbol info on a phone, overlapping HUD panels in portrait, a blurry 1× HUD on hi-DPI screens, incomplete gesture blocking, and no rotation handling. The full audit is in `tests/MOBILE-AUDIT-v0.6.2.md`.

- **Control bar:** a bottom bar on every device, inside the safe area: SOUND, ? (how to play), the main action (SIT DOWN / PULL / FRIDGE / BANK + GO / PAY or GET BURNT / NEXT / AGAIN), and MENU. Every button is at least 44px; most are 48px.
- **Menu:** quality (the Q toggle), CRT scanlines, sound, how to play, and restart run.
- **Info on tap or long-press:** tap or long-press a charm, a shop offer, or a reel symbol to see what it does. Shop offers open an info card with a BUY button, so a stray tap never spends crumbs. Tapping the lever pulls.
- **Pointer Events:** mouse, touch, and pen share one input path. Actions fire on release, a finger that slides off a button cancels, and stale taps from a previous screen are ignored, so nothing double-fires.
- **No scrolling or zooming:** `touch-action:none`, `overscroll-behavior:none`, no callout, selection, double-tap zoom, pinch, or context menu; touchstart and touchmove are blocked with non-passive listeners; safe-area insets are respected.
- **Audio** unlocks on the first tap, with the WebAudio context resumed on pointerup and touchend for iOS.
- **Fit:** the HUD is drawn at device resolution, and it re-lays-out on resize, rotation, and visualViewport changes. In portrait the stats sit in one full-width panel, the shop is a single column, and small screens render the 3D scene a little denser so the reels stay readable.
- **How to play:** shows on the first touch launch and reopens from the ? button (or ? / H on a keyboard).
- **Desktop:** all keys still work. New ones: Esc opens or closes the menu, and 1–4 buy shop offers.
- **Bug fix:** after the first fridge visit, the main button stayed on FRIDGE and kept reopening the shop, so session 2 couldn't be played. It now goes back to PULL.
- **Tested:** a taps-only Playwright playtest (`tests/touch_playtest.py`) at 390×844, 844×390 after a mid-run rotation, 375×667 and 667×375 passes 0 fails with 0 console errors; the desktop playtest (`tests/playtest.py`) still passes.

## v0.6.1 — wider shot, louder art

- **Camera:** pulled back from z 5.15 to 5.6, with the look-at point at y 1.48 (it was 1.42) and the camera at y 1.6 (it was 1.58). The FOV is 44° on 16:9 (it was 42°), 48° on 4:3, and 52° on squarer screens. On portrait phones the FOV widens until the full cabinet and lever fit. The camera is still fully locked and straight-on.
- **Graffiti:** pieces were rearranged to the spots the camera can actually see. BREADLORD and TOASTY sit in the top band on either side of the monitor. PIT moved to the left gutter, out from behind the lever. CRUMBS and a magenta skull are on the right strip, and a big bone skull is on the left. The side walls show in the back corners with a vertical PIT, a vertical TOASTY and skull stencils. The pieces are bolder and more saturated with neon glow passes, and their paint-only glow map catches the bloom while the bricks stay dark and gritty. Magenta and cyan corner uplights and a warm top rim wash the walls. The wall behind the cabinet is dimmed so the reels keep their contrast.

## v0.6 — gritty graffiti look

The basement got tagged, using the @skulrzworld (SkulRz World) X account as the style reference: London street walls, puff throw-ups, drips, stencils, sticker bombs, wheatpaste, and grime. Every piece of art is procedural canvas art with our own words. No photos, logos, or lettering from the account are copied or shipped, and the reference notes stay out of the build.

- **Walls:** tagged brick with a raw concrete band and buffed roller patches, all on one unique 2048px canvas per wall. The canvases carry wet-paint throw-ups (TOASTY, PIT, CRUMBS, BREADLORD), handstyle tags with crowns and arrows, stencils of our toast-crowned X-eye skull and toast, wheatpaste posters ("FEED THE BREADLORD", "ITS ART THERAPY"), sticker-bomb clusters, spray scribbles, drips, damp stains, soot, and cracks. The brick has relief and a little emissive so the paint reads in the dark. The floor has spray splats and a faded stencil.
- **Cabinet:** a spray-painted, scuffed, stickered skin sits over the gold bezels: overspray fades, a drippy magenta/cyan outline around the pay window, tags on the bottom bezel, die-cut and holo stickers on the sides, and scratches. The pay window stays clear. The marquee is now a wet-paint throw-up.
- **Symbol frames:** each NFT card gets a rough spray-paint outline in its tier color, drips into the frame band, grit and scratches, and a tiny tag. The portraits themselves are untouched.
- **HUD:** all lettering uses a stencil face. Big headings use a dripping wet-paint face. Panels get rough spray borders, drips, and tape. Buttons look like die-cut stickers. The layout is the same as v0.5.
- **Unchanged:** the locked camera, v0.5 music, SFX and VFX, the Q low-quality toggle, NFT icons, payouts, and odds.

Fonts are embedded in `index.html` as ASCII subsets, both under the SIL Open Font License 1.1: **Saira Stencil One** (© 2019 The Saira Stencil Project Authors) and **Rubik Wet Paint** (© 2020 The Rubik Filtered Project Authors). License texts are in `vendor/fonts/` and in the zip under `licenses/`.

## Controls

Touch: tap the big button in the bottom bar (or the lever) to pull. Tap or long-press anything for info. MENU has quality, CRT, sound, help, and restart.

- **Pull:** Space, Enter, the PULL button, or the lever
- **Re-pull:** T or R (if you have the Triggered Button charm, once per deadline), or the RE-PULL button
- **Shop / fridge:** X or E after a session, or the FRIDGE button; 1–4 buy offers
- **Confirm / bank / pay / continue:** Enter or Space
- **Menu:** Esc or MENU · **How to play:** ? or H
- **CRT scanlines:** C
- **Quality:** Q (high / low), or MENU → QUALITY
- **Mute / volume:** M, or the SOUND / MUTED button

## The loop

3 sessions per deadline, 7 pulls per session (8 with Pop-Up Timer). Loose crumbs can be spent on charms at the humming vending fridge; what's left is banked and earns a little therapy interest each session. Debts climb: 75, 200, 500, 1,200, 3,000, then higher. Pay the Breadlord or the run ends burnt.

## Symbols

Each of the seven symbols is one of Coty's own skull NFTs, shown as a high-res 512px card with a tier-colored frame, a corner gem, and a small label. Payouts and odds are unchanged from v0.3.

- **Plain Toast** (common, bone frame) — SkulRz PFP #4049
- **Butter Skull** (mid, cyan frame) — SkulRz PFP #4356
- **Jam Skull** (mid, magenta frame) — SkulRz PFP #4429
- **Avocado Toast** (mid, cyan frame) — SkulRz PFP #4553
- **Golden Skull** (rare, gold frame, shimmer) — Messed and Mixed #124 (Pay to Win gold mask)
- **Toasty Skull** (top, yellow frame, pulsing glow) — Mr. Toasty's Skulls #75
- **Burnt Toast** (cursed, glitch-red frame, ember and static) — SkulRz PFP #4340 (flaming skull)

Three Burnt Toast in a line is a Burn: that pull's winnings are wiped, unless a Smoke Detector blocks the first Burn of the session. Lines of 3 or more pay on rows, columns, and diagonals. Sources are in `assets/nfts/SOURCES.md`.

## 15 starter charms

Crumb Tray, Butter Knife, Rubber Skull, Smoke Detector, Pop-Up Timer, Therapy Couch, Glitch Filter, Crust Collector, Extension Cord, World's Okayest Mug, Fork in the Outlet, Sourdough Starter, Triggered Button, Jam Session, Golden Crumbs.

Crossover charms from Kart, Crypt, and Skullz are waiting on Coty's picks and are not in this prototype.

## Graphics (v0.5)

An original looping soundtrack is generated in the WebAudio API — a creepy lo-fi basement synth in the Mr. Toasty vibe, with no third-party audio files. Music starts after the first click or key and swells on the final pulls before a deadline. M or the AUDIO button mutes it. SFX are also procedural: lever clunk, reel whir and per-reel stop thunks, small/medium/big win jingles, a coin-counter tick, a Burnt Toast curse (sizzle, low drone, glitch), shop buy, charm blips, a debt-paid fanfare, and a game-over sigh.

Wins shake the HUD and the post-process (the camera never moves), with crumb, butter-spark, and coin bursts, glow pulses and an animated tracer on paying lines, payout number pops, and a vertical smear on spinning reels. A Burn brings smoke, an RGB-split glitch, a red vignette, and charred-edge flicker. A jackpot is a full-screen flash plus a crumb-and-confetti rain. Dust motes and flickering lights stay as idle ambience. Q still drops particles and post-processing.

## Graphics (v0.4)

The camera is still a locked, straight-on, centered front view — no sway, bob, dolly, or camera shake. Slot icons are 512px NFT face crops with linear filtering, mipmaps, and anisotropy, so they stay sharp at the locked camera. Each card has a tier frame (bone, cyan/magenta, gold, yellow, or glitch red), a corner gem, an idle shine, a holographic sheen on the rare tiers, a gold shimmer on Golden Skull, a pulsing yellow glow on Toasty Skull, and ember-and-static flicker on Burnt Toast. Winning-line tiles pop, scale, and glow. Q drops bloom, shadows, shafts, floor reflection, and some FX for a lighter laptop mode, targeting 60fps by default.

The v0.3 room is unchanged: chrome cabinet, PMREM env, neon tubes, light shafts, reflective floor. Eight of Coty's skull NFTs hang on the back wall as glowing framed screens (live CRT / glitch / scanline). Mr. Toasty's Skulls #75 and Messed and Mixed #124 moved to the reels, so the wall now shows SkulRz PFP #4211 and #4289 in their place, plus Messed and Mixed #58, #74 and #186, and SkulRz PFP #4076, #4173 and #4493. Nothing repeats between the wall and the symbols. Other artists' work is not used.

## Art

Shared Mr. Toasty palette, all on black: yellow `#FFD400`, magenta `#ff00c8`, cyan `#00f0ff`, glitch red `#ff0040`, gold `#e3b303`, bone `#cbbcd9`, toast orange `#ff5a00`. Butter gold, burnt orange, and black are the base; magenta and cyan are glitch accents. RGB-split text is used for headings, Mr. Toasty's lines, and Burn alerts. A hint of sickly green lives only in the basement ambience.

Slot symbols are Coty's NFT portraits in framed cards (linear, mipmapped). Charm icons stay crisp, outlined, 4-tone pixel art, drawn with `imageSmoothingEnabled=false` and nearest-neighbor textures. Tone is jam and crumbs, never blood or gore. Mr. Toasty's lines have no politics and no crude humor.

The room is a PS1-style low-poly basement in Three.js, with a cracked monitor Mr. Toasty sits on, a vending fridge for the shop, and the Breadlord (a moldy bread box) on a shelf.
