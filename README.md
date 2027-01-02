# MDesk

*[English below](#mdesk-in-english)*

Aidez un proche à distance, ou faites-vous aider. Gratuit, pour Mac et PC.

Ce dépôt ne contient que les versions à télécharger.

## Se faire aider

1. **Appelez vous-même** la personne qui vous aide. Un inconnu vous a appelé ? Raccrochez.
2. Ouvrez le lien qu'elle vous envoie, puis téléchargez et installez MDesk.
3. Dans MDesk, dites-lui le numéro affiché.
4. Elle demande à vous aider : vous acceptez, ou non.

Rien ne se passe sans votre accord. Pendant l'aide, un bandeau reste à l'écran et vous arrêtez quand vous voulez. L'image et les fichiers sont chiffrés entre vos deux ordinateurs.

## Aider quelqu'un

MDesk n'a pas de serveur commun : chacun utilise le sien, que MDesk installe pour vous. Personne d'autre ne passe par lui. Une personne qui en a déjà un peut aussi vous inviter.

Il vous faut :

| Quoi | Détail |
|---|---|
| Un serveur chez un hébergeur | Debian 13, vide, 2 Go de mémoire ou plus, avec une adresse IPv4 publique |
| Un nom de domaine | Une seule ligne « A » vers ce serveur, sans ligne « AAAA » |
| Des portes ouvertes chez l'hébergeur | 22, 80 et 443 en TCP ; 3478 en TCP et en UDP |
| Une imprimante | Pour votre fiche de secours, en deux exemplaires |

Dans MDesk : « Aider quelqu'un », puis « Installer mon serveur ». Rien n'est modifié sur le serveur avant votre clic sur « Installer ». Si l'installation échoue, MDesk retire ce qu'il a posé, ou vous dit que quelque chose est peut-être resté.

**Gardez votre fiche de secours.** Sans elle, un ordinateur perdu, c'est votre équipe perdue : personne ne peut la retrouver pour vous.

## Télécharger

| Ordinateur | Fichier |
|---|---|
| Mac, macOS 14 ou plus récent | `MDesk-Libre-<version>.dmg` |
| PC, Windows 10 ou 11 en 64 bits | `MDesk-Libre-<version>-setup.exe` |

Signataire attendu : **Christophe KADRI (KR38QV84RP)**. Si votre ordinateur vous met en garde contre MDesk, ne passez pas outre. Ensuite, MDesk se met à jour tout seul, et refuse une mise à jour qui n'est pas signée.

## Conditions et licences

Éditeur : Christophe Kadri. MDesk est gratuit, fourni **tel quel, sans garantie**, dans les limites permises par la loi. Son code n'est pas public. Vous pouvez l'installer et l'utiliser, chez vous ou au travail. Rien n'interdit de le démonter pour remplacer FFmpeg. Celui qui installe un serveur en est responsable.

Pas de compte MDesk, pas de publicité. Le téléchargement passe par GitHub, qui voit votre adresse Internet.

MDesk utilise des logiciels libres, qui gardent leur propre licence : la liste et les textes sont dans l'application, « À propos ». L'un d'eux, [FFmpeg](https://ffmpeg.org), est sous LGPL-2.1. **Sur demande**, pendant au moins trois ans après chaque version, nous donnons à qui l'a reçue le code source de FFmpeg et de quoi réassembler MDesk avec une version modifiée. De même pour le code source des logiciels libres que MDesk installe sur votre serveur. Écrire à mydynscreen@ckforum.com.

## Signaler une faille ou un abus

**Quelqu'un essaie de vous arnaquer en ce moment ?** Cliquez sur « Arrêter », ou éteignez l'ordinateur. Appelez votre banque si vous avez montré un compte ou payé.

**Une faille ou un abus à signaler** : mydynscreen@ckforum.com. N'écrivez jamais de faille dans un message public.

---

# MDesk in English

Help someone you know remotely, or get help. Free, for Mac and PC.

This repository only holds the downloadable releases.

## Get help

1. **Call the person who helps you yourself.** A stranger called you? Hang up.
2. Open the link they send you, then download and install MDesk.
3. In MDesk, tell them the number on your screen.
4. They ask to help you: you accept, or not.

Nothing happens without your agreement. During the session, a banner stays on screen and you can stop at any time. The picture and the files are encrypted between your two computers.

## Help someone

MDesk has no shared server: everyone uses their own, which MDesk installs for you. Nobody else goes through it. Someone who already has one can also invite you.

You need:

| What | Details |
|---|---|
| A server at a hosting provider | Debian 13, empty, 2 GB of memory or more, with a public IPv4 address |
| A domain name | A single “A” record to that server, and no “AAAA” record |
| Open ports at the provider | 22, 80 and 443 for TCP; 3478 for TCP and UDP |
| A printer | For your recovery sheet, in two copies |

In MDesk: “Help someone”, then “Set up my server”. Nothing changes on the server before you click “Install”. If the installation fails, MDesk removes what it installed, or tells you that something may be left.

**Keep your recovery sheet.** Without it, a lost computer means a lost team: nobody can recover it for you.

## Download

| Computer | File |
|---|---|
| Mac, macOS 14 or later | `MDesk-Libre-<version>.dmg` |
| PC, 64-bit Windows 10 or 11 | `MDesk-Libre-<version>-setup.exe` |

Expected signer: **Christophe KADRI (KR38QV84RP)**. If your computer warns you about MDesk, do not override the warning. After that, MDesk updates itself, and refuses an update that is not signed.

## Terms and licences

Publisher: Christophe Kadri. MDesk is free of charge, provided **as is, without warranty**, to the extent permitted by law. Its source code is not public. You may install and use it, at home or at work. Nothing forbids reverse engineering it to replace FFmpeg. Whoever sets up a server is responsible for it.

No MDesk account, no advertising. The download goes through GitHub, which sees your Internet address.

MDesk uses open-source software, which keeps its own licence: the list and the texts are in the application, under “About”. One of them, [FFmpeg](https://ffmpeg.org), is under LGPL-2.1. **On request**, for at least three years after each release, we give anyone who received it the source code of FFmpeg and what is needed to relink MDesk with a modified version. The same goes for the source code of the open-source software MDesk installs on your server. Write to mydynscreen@ckforum.com.

## Report a flaw or abuse

**Is someone trying to scam you right now?** Click “Stop”, or turn the computer off. Call your bank if you showed an account or paid.

**To report a flaw or abuse**: mydynscreen@ckforum.com. Never describe a security flaw in a public message.
