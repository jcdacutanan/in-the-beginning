# In the beginning

The seven days of creation, told in one living world that builds itself as you scroll. The words are Genesis 1:1 to 2:3, King James Version.

**[Open the site](https://jcdacutanan.github.io/in-the-beginning/)**

![Animals gathered in a meadow at golden hour, with a man and a woman standing hand in hand](og.jpg)

## The days

| Day | What appears | What there is to do |
| --- | --- | --- |
| Before | Darkness upon the face of the deep | Move across the water |
| 1 | Light, divided from the darkness | Gather the light |
| 2 | The firmament, between waters above and below | Touch both waters |
| 3 | Dry land, grass and fruit trees | Plant seven things |
| 4 | Sun, moon and stars | Drag the sky from day to night |
| 5 | Great whales, fish and birds | Tap the whale |
| 6 | Animals, then man and woman | Name three animals, as Adam did |
| 7 | Rest | Be still a moment |
| After | The whole earth, seen from space | Turn it, then try the quiz |

Each finished day is ringed in gold. The garden you plant and the names you give are kept in your own browser, and nothing is sent anywhere.

**Play sound** turns on a soundscape made entirely by code: harp, choir, water, thunder, birdsong, crickets, and a voice for each animal.

**Watch the seven days** plays the whole story by itself. **Read aloud** speaks each verse in your device's own voice, where it has one. Every day has its full passage to read.

## About the text and pictures

The scripture was copied from a public King James text and compared with a second copy. One line each from Genesis 2:19 and Psalm 46:10 is added. The pictures are only an imagining.

## How it's made

Everything is in `index.html`: a WebGL shader for the landscape, canvas for the living things, and Web Audio for the sound. There are no code libraries, photographs or recordings, and no build step. The two typefaces come from Google Fonts. `sw.js` keeps a copy for offline visits.

To run it locally:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Animation is reduced for visitors who ask their device for less motion.

Made with Claude.
