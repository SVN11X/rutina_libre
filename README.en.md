[Lee esta página en español](README.md)

# Rutina Libre

Look up exercises, see how they are done and build your routine in the browser, with no account.

**[Open Rutina Libre](https://svn11x.github.io/rutina_libre/)**

![The Rutina Libre page with buttons to create a routine or identify an exercise.](docs/images/capture-home.en.svg)

## The idea in one minute

At the gym you see an exercise and you do not know its name. And at home you only have a pair of dumbbells.

With Rutina Libre you solve it like this:

1. **🔎 Identify.** Describe it with words, or make a simple drawing of the posture.
2. **🎥 Watch.** The page of the exercise shows its steps, its sources and, for some, a video.
3. **🗓️ Build.** Give your equipment and your maximum time to create a routine.
4. **⬇️ Take it.** Save it and download it as a PDF.

The catalog is not fully reviewed or translated. Some exercises have no steps in Spanish and no video. The app does not judge your technique and does not replace a professional. The site is in Spanish.

## Words you will find

| Word | What it means |
| --- | --- |
| Exercise page | The page of one exercise. |
| Routine | The list of exercises of each day. |
| Dose | How many sets and repetitions to do, or for how long. |
| GIF | A picture that moves. |

## Quick start

To use it, just [open the page](https://svn11x.github.io/rutina_libre/). To try it on your computer you need [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/) 22 or later, the program that runs the project. Type this in a terminal, the window where you give orders with text:

```bash
git clone https://github.com/SVN11X/rutina_libre
cd rutina_libre
npm run serve
```

When the message appears, open `http://localhost:4173/` in the browser.

## One step further: what happens inside

![You search for an exercise, add it to your routine and download it as a PDF.](docs/images/how-it-works.en.svg)

The catalog comes as files of the web site. The search, the drawing, the routine and the PDF run in your browser, so your text and your strokes do not leave it. External videos or links do contact their provider. After the first complete load, several functions keep working offline.

## Go deeper

The documents are in Spanish.

| If you want to | Read |
| --- | --- |
| See the commands, publishing and offline use | [Reference](docs/reference.md) |
| Know what was delivered and what is missing | [Final report](INFORME_FINAL.md) |
| Know where the data and videos come from | [Third parties](THIRD_PARTY.md) |

## Contributing

There is no contributing guide. Before you propose a change, run the tests of the [reference](docs/reference.md).

## License

The code and our own drawings use the [MIT](LICENSE) license. The exercise data, photos, animations and videos keep the licenses of their sources. Each exercise names its source and the details are in [third parties](THIRD_PARTY.md).
