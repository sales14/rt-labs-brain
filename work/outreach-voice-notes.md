# AI voice notes for outreach (draft, awaiting Rafay's approval)
Started 21 Dec 2026. Goal: one universal voice note in Rafay's cloned voice, sent to Instagram leads in the free audit funnel (see outreach-free-audit.md). No names, businesses or niches mentioned, so the same audio works for every lead.

## Universal scripts (pick one, edit freely)
Each is written to sound spoken, not read. About 2.5 words per second.

### A. Free audit, warm (about 30 seconds)
Hey, hope you're well. It's Rafay here from R&T Labs, we're a creative and marketing agency based in Crawley. I came across your page and wanted to reach out, because I think there's real potential there. So I'd like to offer you something completely free. I'll go through your social media and record a short video showing you what's working, what isn't, and exactly what I'd change to bring in more enquiries. No cost and no obligation. If that sounds useful, just send me a message back and I'll get it over to you this week.

### B. Free audit, short and punchy (about 20 seconds)
Hey, Rafay here from R&T Labs. Really quick one. We help local businesses get more out of their social media, and at the moment I'm doing a few free audits. I go through your page on a short video and show you the changes I'd make to get more people finding you and getting in touch. No catch at all. Want me to do one for you? Just reply yes and I'll get started.

### C. Free shoot offer, FILM angle (about 25 seconds)
Hey, hope you're doing well. It's Rafay from R&T Labs, we're a creative agency in Crawley and we do content and video for local businesses. I wanted to reach out because we're offering a free one hour shoot at the moment, so you get proper professional content for your page without paying a thing. No strings attached, it's just a good way for you to see how we work. If you're interested, drop me a message and we'll find a time that suits you.

Why these are universal: they say "your page" and "your business" only, never a name, niche, town or detail from the lead's account. The follow-ups in outreach-free-audit.md already refer back to "the voice note", so they still fit.

## How to record a clean voice sample (for the clone)
- Length: about 2 minutes of continuous speech (Higgsfield accepts 10 seconds to 3 minutes; more clean audio gives a better clone).
- Room: small room with soft things in it (bedroom with curtains and a bed, or a parked car). Avoid kitchens, halls and bare walls, which echo.
- Silence: fridge, fan, heating, TV, phone notifications all off. No music.
- Mic: your phone is fine. Hold it 15 to 20 cm from your mouth, slightly to the side so breaths don't pop. Keep the distance the same throughout. Use a wired or USB mic if you have one.
- App: iPhone Voice Memos, with Settings > Voice Memos > Audio Quality set to Lossless. Or record straight into Higgsfield's Create Voice recorder.
- Voice: talk exactly how you talk in a real voice note to a lead. Same energy, same pace, same accent. The clone copies whatever you give it, so if you sound like you're reading, every note will too.
- One take, no edits, no noise reduction, no effects. Leave a second of silence at the start and end.
- Check it: listen back on headphones. If you hear echo, hum or traffic, record again.

### Passage to read for the sample (about 2 minutes)
Alright, so let me tell you a bit about what we do. My name's Rafay, and I run R&T Labs with my two co-founders. We're a creative and marketing agency based in Crawley, and we work with all sorts of local businesses, from barbers and salons to restaurants, events and brands.

Basically, we split what we do into three things. Build, which is websites, SEO and email. Grow, which is social media management and campaigns. And Film, which is video production and photography.

Honestly, the thing I love most is seeing a business that's doing great work in real life, but their social media just isn't showing it. That happens a lot. People are busy running the business, so posting gets pushed to the bottom of the list. And that's completely fair.

So what we try to do is make it easy. We come in, we look at what's working and what isn't, and we put a proper plan together. Then we shoot the content, we edit it, we post it, and we keep an eye on the numbers every month.

Is it quick? Not always. Good results take a bit of time. But when it clicks, it really clicks. You start getting messages, enquiries, people saying they saw you on Instagram. That's the best feeling.

Anyway, if you've got any questions at all, just let me know. I'm always happy to have a chat, even if it's just to point you in the right direction. Speak soon, take care.

## Making the clone and the notes
- Tool: Higgsfield (connected, Plus plan, 1,103 credits on 21 Dec 2026). Voice clone via Create Voice; the clone fee is charged on creation and shown before you confirm. Each voice note after that costs about 1.35 credits for a 30 second script (ElevenLabs engine inside Higgsfield, quoted 21 Dec 2026).
- Fallback: ElevenLabs directly (Instant Voice Clone), if Higgsfield's clone doesn't sound right.
- Once a script is approved, generate it once, check it, and reuse the same audio for every lead.

## Things to know before sending
- Instagram voice notes are recorded live in the app. As far as I know you can't attach an audio file as a voice note. Options: play the file on a second device while holding the record button (some quality loss), or send it as a short video with the audio over your photo (looks less like a voice note). Test both on your own account first.
- Because the script is universal, you could also just record it yourself once and reuse it. The clone earns its keep when you want new versions, A/B tests or follow-up notes without re-recording.
- Sending the same message to lots of accounts quickly can trip Instagram's spam limits. Keep the pace human.

## Sending as a real voice note from the Mac (BlackHole setup)
1. Install BlackHole 2ch (free): existential.audio/blackhole, or in Terminal `brew install blackhole-2ch` if Homebrew is installed. Needs your Mac password. Restart the Mac afterwards.
2. Audio MIDI Setup (Applications > Utilities): click +, Create Multi-Output Device, tick your speakers/headphones and BlackHole 2ch. This lets you hear the note while it plays into Instagram.
3. Chrome: go to chrome://settings/content/microphone and choose BlackHole 2ch. Allow the mic for instagram.com.
4. Sending: open the lead's DM on instagram.com, set Mac sound output to the Multi-Output Device, hold or click the mic button, play the voice-note file (QuickTime or Finder preview), stop recording when it ends, send.
5. Afterwards: set Chrome's mic and Mac output back to normal so calls still work.
Test on a DM to Tee first and listen on a phone.

## Where this stands (26 Dec 2026)
- Rafay's idea: make the universal note once as an MP3 or MP4. It works if you then play it into each lead's DM by hand. About 30 seconds per lead
- Advice: no bots. Automated sending breaks Instagram's rules and risks the account, and every send needs Rafay's yes
- Still needed from Rafay: pick script A, B or C, and record the 2-minute sample
