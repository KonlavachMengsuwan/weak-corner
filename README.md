[![Predict the Weak Corner. Four lamps illuminate a nine-region grid. Play the lighting challenge.](docs/figures/cover.png)](https://konlavachmengsuwan.github.io/weak-corner/)

<p align="center">
  <strong><a href="https://konlavachmengsuwan.github.io/weak-corner/">Play the game</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://konlavachmengsuwan.github.io/weak-corner/#tutorial">Start the tutorial</a></strong> &nbsp; · &nbsp;
  <a href="https://konlavachmengsuwan.github.io/weak-corner/output/pdf/Weak-Corner-Guidebook.pdf">Guidebook</a> &nbsp; · &nbsp;
  <a href="https://konlavachmengsuwan.github.io/weak-corner/output/pdf/Trial-worksheet.pdf">Worksheet</a> &nbsp; · &nbsp;
  <a href="https://konlavachmengsuwan.github.io/weak-corner/examples/Weak-Corner-example-CSVs.zip">Example CSVs</a>
</p>

**Predict the Weak Corner** is a browser game about how light reaches a camera. Four lamps illuminate a uniform surface. Change the spacing between the lamps and the darkest spot can move. Can you tell where the camera will record the lowest reading?

## Play your first round

[![The challenge screen. Two selectable heat maps share a front edge at the top. Purple means dimmer and yellow means brighter.](screenshots/challenge.png)](https://konlavachmengsuwan.github.io/weak-corner/)

1. **Find two weak spots.** Select the dimmest region in A and in B. Each region represents an average. Use **Show values** if a dark patch catches your eye.
2. **Choose the more even layout.** Compare all nine regions in each map. Choose A, B or Tie.
3. **Lock your predictions** and select **Reveal results**. Earn one point for each correct minimum and one for the more even layout. Try **Rebuild** with a new lamp arrangement.

[See the phone layout](screenshots/mobile.png) · [Inspect the lamp positions](screenshots/setup.png) · [Download the offline game](https://github.com/KonlavachMengsuwan/weak-corner/archive/refs/heads/main.zip)

> The two rounds use simulated light maps and fictional camera readings. They teach comparison methods. A practice score cannot establish the accuracy of a real camera.

## Bring the game to a workshop

Print the challenge poster first. Give each player a blank worksheet and keep the camera tables closed until everyone has recorded their picks. Use the second poster to discuss what happens when the file is mirrored.

| [**01 · Play the challenge**](https://konlavachmengsuwan.github.io/weak-corner/output/pdf/Play-the-Challenge.pdf) | [**02 · Read the results**](https://konlavachmengsuwan.github.io/weak-corner/output/pdf/Read-the-Results.pdf) |
|:---:|:---:|
| [![Poster showing a four-lamp array, three instructions and a QR code to play.](docs/figures/play-poster.png)](https://konlavachmengsuwan.github.io/weak-corner/output/pdf/Play-the-Challenge.pdf) | [![Poster showing how mirroring moves the lowest reading to the opposite corner while leaving CV unchanged.](docs/figures/read-poster.png)](https://konlavachmengsuwan.github.io/weak-corner/output/pdf/Read-the-Results.pdf) |
| A3 PDF · Scan to play | A3 PDF · Scan for the tutorial |

| Resource | What to use it for |
|---|---|
| [20-page illustrated guidebook](https://konlavachmengsuwan.github.io/weak-corner/output/pdf/Weak-Corner-Guidebook.pdf) | Follow the screenshots on pages 3 to 12. Example picks appear on page 6 and results on page 9. |
| [Fillable trial worksheet](https://konlavachmengsuwan.github.io/weak-corner/output/pdf/Trial-worksheet.pdf) | Record the setup, three predictions, results and a follow-up check. Print one copy per round or save a completed PDF. |
| [Eight example CSVs](https://konlavachmengsuwan.github.io/weak-corner/examples/Weak-Corner-example-CSVs.zip) | Unzip the two rounds. Open `START-HERE.txt` to check the file pairs and practice settings. |

## Learn to import a trial

The [eight-step tutorial](https://konlavachmengsuwan.github.io/weak-corner/#tutorial) guides you from two lighting grids to a scored comparison. Use the files you downloaded or choose the built-in pair. Three questions give you feedback on the weakest region, uniformity and rank agreement. Retry any question without changing the predictions you locked.

![Flowchart. Load both grids, lock three predictions, then attach both targets. Check coverage, orientation and wavelength before comparing regions.](docs/figures/workflow.png)

**Match the files by round and layout.** Start with the two grids on the left. Add the camera tables on the right after locking your predictions.

| Round | Chamber grid A | Chamber grid B | Camera table A | Camera table B |
|---|---|---|---|---|
| First setup | [layout-A.csv](https://konlavachmengsuwan.github.io/weak-corner/examples/layout-A.csv) | [layout-B.csv](https://konlavachmengsuwan.github.io/weak-corner/examples/layout-B.csv) | [target-1-A.csv](https://konlavachmengsuwan.github.io/weak-corner/examples/target-1-A.csv) | [target-1-B.csv](https://konlavachmengsuwan.github.io/weak-corner/examples/target-1-B.csv) |
| Rebuild | [rebuild-A.csv](https://konlavachmengsuwan.github.io/weak-corner/examples/rebuild-A.csv) | [rebuild-B.csv](https://konlavachmengsuwan.github.io/weak-corner/examples/rebuild-B.csv) | [target-2-A.csv](https://konlavachmengsuwan.github.io/weak-corner/examples/target-2-A.csv) | [target-2-B.csv](https://konlavachmengsuwan.github.io/weak-corner/examples/target-2-B.csv) |

<details>
<summary><strong>See the practice settings and screenshots</strong></summary>

| Where you are | What to enter |
|---|---|
| [Import trial](screenshots/example-csvs.png) | Give the setup a name. Choose **Synthetic exercise**, **Dark-corrected counts (DN)**, **750 nm** and a floor of **0**. Mark any previous access to the targets. |
| [Light maps](screenshots/tutorial.png) | Pick one region in each layout and the more even layout. Select **Lock predictions**. |
| [Add target files](screenshots/target-import.png) | For each example, select **Full 2D area** and **Front at top**. Enter **450 mm** width, **300 mm** length and **100%** valid area. |
| Tutorial summary | Choose **Save comparison CSV** before you finish. The tutorial keeps your main game and logbook unchanged. |

![A player checks numerical region averages in the Rebuild tutorial before locking predictions.](screenshots/tutorial.png)

You can close the tutorial and resume in the same tab before reloading. To create a logbook entry, use **Import trial** in the main game.

</details>

## Read the results

| Question | Measure | What to look for |
|---|---|---|
| Where is the weak spot? | Lowest regional mean | Find the smallest target value. A bright region can have the largest absolute departure from the mean. |
| Which layout is more even? | Sample coefficient of variation (CV) | Lower CV means less spread relative to the mean. Check mean brightness separately. |
| Do the maps agree? | Spearman’s rank correlation (ρ) | A value near +1 means similar ordering. Check the lowest region separately because the two bottom ranks can swap. |

**A quick experiment.** Imagine eight readings of 100 and one of 88. Mirror the table from left to right. The sample CV stays at **4.05%**, but the region you need to inspect moves to the opposite side.

![A front marker shows that the file is mirrored. Its 88-count reading moves from file position R9 to physical region R7.](docs/figures/orientation.png)

<details>
<summary><strong>Reveal both rounds’ answers and the worked comparison</strong></summary>

| Round | Source | Weakest in A | Weakest in B | More even |
|---|---|---|---|---|
| First setup | Light model | R9 | R1 | B |
| First setup | Fictional target | R9 | R1 | B |
| Rebuild | Light model | R3 | R7 | A |
| Rebuild | Fictional target | R3 | R1 | B |

![The first layout comparison favours B in both sources. In Rebuild, the two CV lines cross and the model favours A while the target favours B.](docs/figures/uniformity.png)

**What changed in Rebuild B?** The two lowest regions switched places. The model puts R7 first and the camera puts R1 first. The remaining seven ranks agree, giving ρ = 0.983. A prediction that follows the model exactly earns 3/3 in First setup and 1/3 in Rebuild.

[Inspect the comparison screen](screenshots/comparison.png) · [Check the two rank maps on page 17](https://konlavachmengsuwan.github.io/weak-corner/output/pdf/Weak-Corner-Guidebook.pdf#page=17)

</details>

<details>
<summary><strong>See how the four lamps are arranged</strong></summary>

![Two lamp arrays. The horizontal spacing changes from 140 to 280 mm and the centre moves as well.](docs/figures/chamber.png)

The colours represent simulated light on the surface. The light cones and heights are schematic. Both spacing and centre offset change, so this exercise compares complete layouts.

</details>

## Keep or share a trial

![File choices for a regular trial. Before revealing, use Prediction CSV or Save resume file. After comparing, use Export CSV or Download record.](docs/figures/exports.png)

**To share a prediction**, choose **Save resume file** and give the JSON file to the person holding the readings. They can use **Logbook → Restore JSON** and add the targets. Once the comparison is complete, the CSV contains 18 rows, one per region and layout.

**To work offline**, [download the game](https://github.com/KonlavachMengsuwan/weak-corner/archive/refs/heads/main.zip), extract the folder and open `index.html`. The game processes files in your browser. Online and offline copies have separate logbooks. Save a JSON backup before changing devices or clearing browser data.

**For your own recordings**, use two 96 × 64 chamber grids and two uniform-target tables with the header below. Read the actual settings from the acquisition log. Verify the physical front marker, coverage and exact wavelength in both files. Use the offline copy for confidential data.

```csv
nm,R1,R2,R3,R4,R5,R6,R7,R8,R9
```

The game accepts tied minima. If the mean signal is too low, it withholds affected scores. Keep the original data, acquisition notes and a separately dated prediction for an independent comparison.

