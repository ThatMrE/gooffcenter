# Off Center

A week of art, music and building in twelve empty lots. Cleveland, August 18–25, 2028. We leave. The good stuff stays.

**Live site:** [https://gooff.center](https://gooff.center)

## Preview locally

The site is one static page. There is no install and no build step.

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

The signup and open-call forms are [Netlify Forms](https://docs.netlify.com/manage/forms/setup/). On gooff.center a submit is stored in the Netlify dashboard. On a local preview the post has nowhere to land, so the form shows its error line. That is the expected local result.

## Photography

Image credits and licences are in [assets/CREDITS.md](assets/CREDITS.md). The page hotlinks Wikimedia Commons. To download copies into `assets/` from a machine that can reach Commons:

```bash
./tools/fetch-assets.sh
```
