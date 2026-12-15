# Parallax

Find the TypeSafe logo among 1,459 glyphs with Jev 1.14. The entire app lives in [parallax.html](parallax.html).

| [Narrated explainer · 1:06](docs/Parallax.mp4?raw=true) | [Live Jev 1.14 search · 0:34](docs/Parallax-Jev-1.14-live.mp4?raw=true) |
| --- | --- |
| [![Can you find the TypeSafe logo among 1,459 glyphs?](docs/Parallax-explainer.webp)](docs/Parallax.mp4?raw=true) | [![Three curved trails converge on the same glyph in the live search.](docs/Parallax-live.webp)](docs/Parallax-Jev-1.14-live.mp4?raw=true) |
| An offline example shows how Parallax learns from comparisons and traces a manually selected glyph. English captions available. | Jev found the logo in two requests. All three views agreed on the same glyph. Silent recording · [API responses and timings](docs/Parallax-Jev-1.14-live.json) |

## Run offline

Open `parallax.html` in a browser and click **Preview learning**. To follow any glyph back to its original position, click it and choose **Trace through all views**. No installation or API key required.

## Run with Jev

From the project folder, use Node.js 20 or newer with your TypeSafe API key.

```sh
export TYPESAFE_API_KEY="your-key-here"
node parallax.html
```

Open the local URL printed in the terminal and click **Run Jev**. Press Ctrl+C to stop the server. The server reads the key only from the environment. No npm install is needed.

## How it works

Parallax uses two trees to answer two different questions. A **vantage-point tree (VP-tree)** finds shapes that look alike. An **R-tree** finds shapes that overlap a rectangle. A glyph keeps the same ID as it moves between layouts, so three different boxes can all point back to one original location.

![Flowchart showing how 12 Jev comparisons train the VP-tree distance metric, three layouts feed a second Jev request, and an R-tree maps matching boxes back to the original glyph.](docs/Parallax-flow.png)

### 1. [Learn what looks alike · 0:10](docs/Parallax.mp4#t=10)

Parallax joins nearby bright pixels and labels connected components. It keeps each glyph’s original bounds and encodes its shape with 330 numbers across five features. The pentagon shows how much weight goes to interior pattern, outer contour, enclosed space, aspect ratio, and ink density.

The first VP-tree helps pick 12 trios where the features disagree. For example, the left glyph might have the same outline as the center, while the right one has the same interior pattern. **Request 1** sends all 12 trios as separate `choice` questions without the reference logo. Parallax fits the five weights to Jev’s left and right probabilities using a regularized logistic loss.

### 2. [Build three views · 0:28](docs/Parallax.mp4#t=28)

Parallax rebuilds the VP-tree using the learned distance. Each branch separates glyphs near a pivot from those farther away. The triangle inequality lets the search skip branches that cannot contain a closer neighbor.

A glyph is rarer when its six closest neighbors are farther away on average. A recursive layout gives rare shapes more room while keeping all 1,459 glyphs in every view. The three layouts emphasize similarity, rarity, and shuffled placement.

### 3. [Locate the logo · 0:38](docs/Parallax.mp4#t=38)

**Request 2** sends the three views and the reference logo together. Three `box` questions ask for the logo’s bounds, one per view. A fourth question, `noul`, asks whether the first view contains the exact mark.

### 4. [Trace the result · 0:53](docs/Parallax.mp4#t=53)

The R-tree groups nearby glyph rectangles so Parallax can quickly find the ones touching each predicted box. It ranks candidates by **intersection over union** (overlap area divided by combined area). The curved trails show how the winning IDs map back to the source.

Parallax accepts a match only when all three boxes clearly select the same glyph, each box has at least 50% confidence, and the presence score reaches 65%. If the views disagree, you can review the candidates and request a closer look.

The first live search batches **16 questions into two requests**. The tab reuses the learned weights, so each later search or optional refinement takes one more request.
