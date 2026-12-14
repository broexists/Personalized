# PersonalTube

A personal website that shows only videos that pass a filter, to use instead of YouTube's feed.

## Run

```
python -m http.server
```

Then open http://localhost:8000. Videos cannot play inside the page if `index.html` is opened directly from a file.

## Pages

- **Home**: software engineering, AI coding, communication, discipline and habits
- **Physics and space**: quantum physics, black holes and relativity, the universe, planets and the solar system. These videos are kept out of Home.
- **Search** covers every video, including physics and space
- **Watch later**, **History**, "Worth it" ratings and rating export

Ratings, saved videos and history stay in your browser (`localStorage`).

## Editing

Everything is in `index.html`:

| Name | What it holds |
|---|---|
| `VIDEOS` | one object per video: `id` (YouTube id), `topic`, `title`, `channel`, `summary`, `dur` (seconds, 0 if unknown), `comments` |
| `TOPICS` | page routes and names |
| `SUBS` | section headings on the Physics and space page; each physics video has a matching `sub` |
| `ICONS` | menu icons |

A physics video may also have a `label`, shown on its card and watch page:

- **Speculative**: an untested idea, interpretation or proposal
- **Partly speculative**: established physics mixed with open questions
- **Recorded…** / **Made in…**: old enough that some content is out of date

Colours: `#000000`, `#1C1C1C`, `#3D3D3D`, `#7D7D7D`, `#B0B0B0` only.

## How videos are chosen

- Accuracy over popularity: working physicists and established science channels
- No motivational hype, news or product promotion
- Selection, summaries and labels come from titles, descriptions and dataset summaries, not from watching the videos
- Physics links were checked against the HackerTube dataset and web search results on 2026-12-14. Videos can be removed later by their uploaders.

## Credits

Video data, summaries and Hacker News comment links: [HackerTube](https://hackertube.org) (ODC-By 1.0), built on [open-index/hacker-news](https://huggingface.co/datasets/open-index/hacker-news). Comments belong to their authors. Not affiliated with YouTube or Hacker News.
