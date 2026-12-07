# Himanshu & Ishika — #HIonLove wedding invitation

Upload this whole folder as it is to Vercel (vercel.com/new), Netlify Drop (app.netlify.com/drop) or GitHub Pages. Then share the link on WhatsApp.

## Files
- index.html: the invitation. All dates, venues, dress codes and names are in the DATA block near the bottom.
- music.mp3: "Aaj Sajeya", starting at the build-up. It plays when a guest taps "Open the invitation".
- couple-namaste.webp, couple-embrace.webp: the couple illustrations in the opening and closing scenes.
- bg-*-lg.webp, bg-*-sm.webp: the backdrop for each celebration, in desktop and phone sizes.
- HIonLove-invitation.pdf: the 5-page offline version behind the "Download PDF" button.
- og.jpg: the image WhatsApp shows when the link is shared.
- HI-logo.svg, HI-logo.png: the monogram, as a scalable vector and a transparent high-resolution PNG.

## After deploying
In index.html, the og:image tag already points to https://amayush-cmd.github.io/hionlove/og.jpg. Change it if you host somewhere else. WhatsApp only shows the preview image when the address is complete.

## Phones and WhatsApp
This one file is built to open from a WhatsApp link on both iPhone and Android, and in any phone browser, so there's no separate version.
Music starts when the guest taps "Open the invitation". If a phone refuses the first try, the music button pulses with "Tap for music".
