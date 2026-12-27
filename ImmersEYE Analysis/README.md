# ImmersEYE Analysis — Version 1 · Group view

Analyse eye-tracking CSV files exported by Unity on a Mac or Windows PC. This desktop app works with the ImmersEYE study and compatible exports from other Unity projects, including HTC VIVE Focus Vision studies. You can analyse recorded data without opening Unity or connecting a headset.

**[Download the desktop app for macOS or Windows](https://github.com/MATESensoryVR/ImmersEYE/releases/tag/analysis-v1-group)** · Version 1 · Research preview

[Home](#1-home) · [Recordings](#2-recordings) · [Visualizer](#3-visualizer) · [Group average](#group-average) · [Results](#4-results) · [Statistics](#5-statistics) · [Export](#6-export) · [Troubleshooting](#troubleshooting)

![Visualizer showing a synthetic gaze heatmap over three labelled targets](screenshots/visualizer.png)

*The synthetic recording shows where samples fell around a paused frame. The bright spots combine several moments within the selected time window.*

**What you can learn** — Which objects received gaze? How soon did gaze reach an item? How much eligible viewing time fell on it? How do attention and sensory ratings vary across products? ImmersEYE reads existing recordings. It cannot recover an object identity or camera pose that the recorder never saved.

All screenshots use invented data. The example records eight simulated participants in four blocks. Only Block A has observer video and camera metadata. The separate ratings example uses four fictional products.

**Using an earlier build?** Download and extract the complete updated package. Keep the [original Version 1](https://github.com/MATESensoryVR/ImmersEYE/releases/tag/analysis-v1) if you need to repeat an earlier analysis. The group update identifies itself as `analysis-v1-group` in exported settings. The individual viewer remains available, with dark backgrounds in Layers, AOI check and I-VT.

## Install and start

Choose the ZIP for your computer under **Assets**. The GitHub source archives contain the Unity project. The two desktop ZIPs include their own runtime.

| Computer | Steps |
| --- | --- |
| Apple Silicon Mac, macOS 14 or newer | Extract the macOS ZIP. Move **ImmersEYE.app** to Applications and open it. This build is ad hoc signed and has no Apple notarisation. If macOS blocks it, consult your administrator. |
| Windows x64 | Extract the entire Windows ZIP into a permanent writable folder such as Documents. Open the **ImmersEYE** folder and double-click **ImmersEYE.cmd**. Optionally run **Create desktop shortcut.cmd** to add the MATE DSS icon. Moving the folder requires recreating the shortcut. |

The original Version 1 ran on a user’s Windows PC. The updated Windows archive was checked for file integrity and contents. Its application code was exercised on macOS, with a Windows launch still unverified. The Windows package is unsigned. Run **Diagnose.cmd** if startup fails. Logs are in `%LOCALAPPDATA%/ImmersEYE` on Windows and `~/Library/Logs/ImmersEYE` on macOS.

### If macOS displays “ImmersEYE” Not Opened

Apple has not notarised this research preview. A successful local launch does not establish that a downloaded copy is safe.

1. Choose **Done** to dismiss the warning. Check that the ZIP came from this project's release page. Compare its SHA-256 digest with the matching line in **SHA256.txt**. In Terminal type `shasum -a 256 ` followed by a space, drag the ZIP into the window and press Return. A match checks file integrity only.
2. If the file differs, the source is uncertain, or macOS reports malware or damage, stop. Ask your administrator for help.
3. Only if you trust this specific copy and your organisation permits it, follow [Apple’s instructions](https://support.apple.com/en-us/102445). After trying to open the app, go to **System Settings → Privacy & Security**, find the blocked app, choose **Open Anyway**, then confirm if prompted. Leave system-wide security settings enabled.

### Try it with the supplied examples

[Download the synthetic practice files](https://github.com/MATESensoryVR/ImmersEYE/releases/download/analysis-v1-group/ImmersEYE-Analysis-Examples.zip) and extract them. The desktop ZIPs also include these files in **Examples**.

| Goal | Start here | Expected result |
| --- | --- | --- |
| Inspect a gaze recording | **Home → Import gaze** and choose the **Demo** folder. Select **Add videos** and choose the same folder if needed. | 8 participants, 32 recordings, 8 videos and 4 blocks |
| Match the screenshot above | In **Recordings**, open P001 / S01 / BLOCKA. Pause at frame 60. In **Layers**, set ± ms to 1100, enable Heatmap, disable Gaze, set σ to 31 and select Square root. | Three targets appear at 3.000 seconds. |
| Reproduce the density map | In **Results**, select S01 and BLOCKA. Leave participants and the exact label blank. Run analysis. | Eight contributors in Group maps |
| Try a statistical test | Choose **Statistics → Load ratings CSV** and open [example-ratings.csv](Examples/example-ratings.csv). | Four numeric attributes for eight participants across four products |

The synthetic ratings are separate from the gaze recordings. Keep them outside **Demo**. The steps below also apply to your own data.

## First analysis

1. Open **Recordings** and import your CSV files. Choose **Map Unity CSV** if your columns use different names.
2. Open **Results**, select one session, leave the block filter at **All** and click **Run analysis**.
3. Check **Quality**, **Issues** and **Items** before interpreting the measurements.
4. Choose **Export → Export group** for the results bundle. For statistical tables, use **Statistics → Save statistics**.

The six toolbar buttons move between sections on one page. Video is optional for numerical analysis.

## 1. Home

Check the participant, recording, video and block counts against your study plan. **Import gaze** opens the study folder picker. **Add videos** matches observer recordings. **Analyse** runs the current Results settings after import. Click the MATE DSS logo to visit the research group’s website.

![Home showing study counts, media coverage and eligible gaze](screenshots/home.png)

**Read the two indicators separately.** Media coverage counts gaze recordings that have both video and camera metadata. Here, 8 of 32 gives 25%. Gaze quality reports the proportion of eligible samples after analysis, about 94% in this example. A high percentage does not verify calibration or the location of projected points.

## 2. Recordings

Use this section to check file matches and open one participant’s recording.

- **Study / gaze folder** scans a standard study folder. **Individual CSV** opens a single standard file. After adding files to a folder, choose **Rescan**.
- **Map Unity CSV** accepts one or more files sharing a header, with one recording per file. Match participant ID, session ID, condition or product, timestamp, gaze validity and the three gaze direction components. Set the timestamp units. Validity accepts true/false or 1/0. Map available hit-object and area of interest (AOI) fields to preserve Unity’s labels.
- **MP4 folder** searches for videos. Use **Attach MP4** for a selected recording. Where available, keep the same filename stem for the gaze CSV, MP4 and `.frames.csv` camera metadata. Confirm world coordinates and the shared unscaled time basis only when supported by the recorder.
- Search for the participant, select a row and click **Open selected**. Check any timing or missing-file warnings before using overlays.

![Recordings table with one matched recording and rows without video](screenshots/recordings.png)

### How file matching works

The standard folder scanner looks for the participant, session and block in the filename. These three files describe one attempt in the example.

```text
Demo/
  P001_S01_BlockA_raw_gaze.csv
  P001_S01_BlockA.mp4
  P001_S01_BlockA.frames.csv
```

The first file contains samples. The second shows the observer’s view. The third links decoded video frames to Unity timing and camera geometry. **Absent** means a companion file was not found. **Not inspected** means the video still needs to be opened. Keep different attempts separate when their identifiers match.

### Map another Unity project

<img src="screenshots/mapping.png" alt="Unity CSV mapping dialog with starred required fields, time units and world-coordinate confirmation" width="510">

The mapper suggests columns from their headers. Review each starred field and scroll down to the optional mappings before choosing **OK**.

| Field | What to select |
| --- | --- |
| Participant, session, block | Stable identifiers for the person, visit and condition. Use one combination per file. |
| Unity time | A numeric timestamp per sample. If a one-second interval increases the value by 1,000, choose **Milliseconds**. |
| Combined gaze valid | The recorder's Boolean flag. A valid direction and a successful object hit are separate facts. |
| Combined gaze direction X, Y, Z | The three components of the same direction vector. Pixel coordinates and hit positions have different meanings. |
| Gaze origin, hit coordinates and gaze hit | Map available spatial fields and the hit flag if the recorder supplies them. |
| Object and AOI fields | Map the actual object name, AOI found flag, name, ID and category separately. This preserves distinctions between a mesh and its parent. |

Enable the world-coordinate checkbox only when the direction and camera geometry share Unity world space and their clocks match. Leave **Original MATE food study checks** off for other projects.

## 3. Visualizer

Inspect where gaze samples fall in a recording. Use **Play**, **Pause** and the frame slider. **Expand viewer** opens a resizable window with **Full screen**. Choose **Return to dashboard** or press Escape to return.

- **Layers** controls gaze, heatmap, fixations, scanpath and labels. For a static item, select **World hits**, filter by `hit_object_name` and choose the object. Set the time window to **Current frame** for an instantaneous check. Use **Focus on gaze** to zoom and **Full frame** to reset.
- **AOI check** compares projected points with a visible boundary. Pause, select an object, hide overlays, click **Draw polygon**, mark the corners and finish. Review the inside and outside counts. **Clear polygon** lets you trace again.
- **I-VT** identifies candidate fixations from gaze velocity. Set speed, minimum duration and maximum gap, then choose **Apply to recording**. Run Results again to update group measurements.

Unity supplies the object and AOI assignments. A child mesh can belong to a larger parent AOI. An absent hit stays unknown. Projection needs matching camera metadata and timing. A polygon check alone cannot establish tracking accuracy. Moving items require synchronised poses or per-frame masks.

### Choose the right view

| Control | Effect on the display |
| --- | --- |
| World hits • static | Reprojects recorded world hit points into the selected camera view. Use this for stationary objects. |
| Rays • viewport | Shows directions in viewport space. A projected direction alone cannot identify the object. |
| ± ms | Includes gaze before and after the frame. ±250 ms spans roughly half a second. Set zero for **Current frame**. |
| Gaze, Fixations and Scanpath | Compare individual samples with candidate events and their sequence. Duration and Labels add context. |
| σ pixels, Minimum N | Wider smoothing blends nearby samples. Minimum N suppresses a heatmap with too few contributing points. |
| Opacity, Palette and Display | Adjust visibility. Square root makes sparse regions easier to see. Review the legend when comparing maps. |

### Check a single object

![AOI check with the centre target outlined and the selected hit points displayed](screenshots/outline.png)

In the example, select **Filter by → hit_object_name** and **AOI / object → Target_B**. Hide the points and heatmap before tracing. Under **AOI check**, click **Draw polygon**, trace the visible edge of the centre target, then click **Finish polygon**. Turn Gaze back on. The example has 76 included points inside the outline. Check outside points before using **Heat from inside hits only**. Seeking to another frame clears the tracing.

**I-VT settings** control the maximum angular speed, minimum event duration and longest permitted sample gap. The initial settings are 30°/s, 100 ms and 100 ms. These are starting values. Choose settings appropriate for your sampling rate and design, document the choice and compare the sensitivity export.

### Group average

1. Import all participants’ gaze files and matching camera metadata. Open one recording and pause at the frame of interest. For the entire scene, leave **AOI / object** at **All**. To study a specific item, choose its exact label.
2. Select **Visualizer → Group average**. This uses all imported participants in the open session and block, the current object filter and full recordings. It uses the I-VT settings shown and equal participant weights. It replaces the latest Results calculation. Save that calculation first if you need it.
3. Choose a projection in the left menu and a layer in the next menu. Zoom up to 8× and drag the image to pan. **Save PNG** writes a labelled full-map figure. Close the window to return to the individual recording.
4. For a subset of participants, a shared elapsed interval or several tasks, use **Results → Run analysis → Group maps**. The map selector separates each session and block. **Expand** reopens the large viewer. Check **Issues** for missing camera data, timing problems and excluded recordings.

![Synthetic group heatmap with participant means and the group mean on a fixed scene](screenshots/group-average.png)

**Projection matters.** Viewport coordinates describe where people looked relative to their own camera. Each projected sample uses its recording’s camera pose. A shared viewport position can represent different objects. **Static scene** projects recorded world hits onto the paused camera frame and uses the full selected interval. It appears when a matched frame is open for the selected session and block and qualifying hits project inside that frame. Use this overlay only when scene geometry, world origin, scale and object locations agree across recordings. Moving objects and occlusion can invalidate it. Verify object identity in **Items** and inspect the original Unity labels.

| Layer | Interpretation |
| --- | --- |
| Gaze heatmap | Distribution of selected, projected gaze samples. Equal participant weighting gives each contributor the same total mass. |
| Fixation heatmap | Distribution of projected I-VT event centres. Each contributor with a candidate has equal total weight, split equally across that person’s events. |
| Fixation points | Cyan dots show one average location per person with a projected candidate. The orange cross is the average of those participant means. |
| Heatmap + points | Gaze density and participant means together, with the group mean overlaid. |
| All fixation points | One dot for each projected I-VT candidate. The orange cross still weights people equally. |

**How the average is calculated.** An event centre is the mean position of its selected, visible samples. Within each recording the software averages the centres of the person’s events. The final point is the arithmetic mean of those participant means. For example, means at 20% and 80% of the width give a group mean at 50%, even if one person supplied more fixations. A mean can fall between objects. A contributor with gaze and no projected events adds zero to the average count and has no fixation location. A missing recording supplies neither a location nor a count.

![All projected candidates for a synthetic block](screenshots/group-points.png)

**Practice with the supplied simulation.** At the default 30°/s, 100 ms minimum duration and 100 ms maximum gap, Block A has no I-VT candidates. The gaze heatmap still works. For these screenshots only, the speed threshold was raised to 250°/s with both times at 100 ms, σ at 14 and Linear display. Open the first Block A recording at frame 60, choose **All**, run **Group average** and switch to **Static scene**. The eight simulated people give 58 projected candidates. Restore the original settings after the demonstration and choose thresholds independently for research data.

![Equal-person fixation density from the same simulated recordings](screenshots/group-fixation.png)

## 4. Results

Compare participants and conditions. Leave participant IDs blank for everyone or enter comma-separated IDs. Choose a session and block, then optionally set an elapsed time window and an exact item or AOI filter. Choose equal participant weighting or sample weighting for the density map. Click **Run analysis** after changing filters.

| Tab | What to check |
| --- | --- |
| Quality and Issues | Eligible gaze, missing recordings and exclusions. Missing exposure does not imply zero attention. |
| Recordings and Participants | Per-recording and participant summaries. Check duration and sampling rate before comparing counts. |
| Items and Allocation | Use Items for the specific object hit and its recorded AOI. Allocation pools by assigned AOI name. Identical item names and IDs cannot be separated retrospectively. |
| Fixations | Review candidate events. A selected event can include time outside the filter when only part of it intersects the selection. |
| Group maps | Pick a session and block, then switch between heatmaps, mean locations and all candidate points. Inspect the displayed contributor count before comparing maps. |

For a specific item, filter by `hit_object_name` and enter its exact Unity name. Compare `selected_share` (fraction of eligible samples), `selected_contiguous_s` (adjacent selected intervals within the gap threshold) and `selected_first_gaze_s` (time from the first finite timestamp).

![Group density for eight simulated participants in one block](screenshots/results.png)

**Participant equal** normalises each contributor’s histogram before pooling. **Sample weighted** pools counts first, giving more weight to recordings with more projected samples. These weights control gaze density. Fixation heatmaps and group mean locations always give contributors equal weight. Colours scale to the maximum of each image. Use the numerical grids to compare magnitudes.

![Items table showing Target_A, Target_B and Target_C with their recorded identifiers](screenshots/items.png)

### Worked example — attention to Target_B

1. Inspect **Items** and copy the exact spelling from the item column. Set the Results field to **hit_object_name** and enter **Target_B**. Keep the time range open and click **Run analysis**.
2. Compare **Recordings → selected_samples** and **selected_share**. If 120 of 400 eligible samples match, the share is 0.30. The denominator is all eligible samples in that recording, even when an elapsed-time filter narrows the selection.
3. **Allocation → share** uses the filtered samples as its denominator. It can reach 1.00 after filtering to one item. Use the recording-level share to compare attention against the whole recording.
4. For duration, **selected_contiguous_s** adds only positive intervals between adjacent selected samples within the gap threshold. **selected_event_s** sums complete intersecting fixation candidates. These can differ.
5. Clear the exact label and run again before comparing all items. Use **Sources** to verify input paths, **Mapping** to review labels and **Viewport** to check contributor counts. **Group** summarises participant totals. **AOI_Group** reports average shares by session, block and AOI.

## 5. Statistics

**Use gaze results** loads the latest comparison. Opening Statistics with imported recordings and no results starts analysis using the current filters. For ratings, click **Load ratings CSV**. Supply one row per participant and condition. Use `product` or `block_name` for the condition column. Match ratings and gaze in the same table before import if you want to analyse them together.

Example header for a combined table

```csv
participant_id,product,sensory__liking,sensory__sweetness,gaze__dwell,gaze__latency
```

Choose a method. **Auto-detect attributes** suggests populated, varying fields. Review the selection against your research question. Click fields to change them or choose **Clear** and select manually. Hover over a field for its original header. Click **Calculate**, review the excluded rows and choose **Save statistics** to save inputs, settings, tables and any map or tree.

![Statistics using the ratings example with liking automatically selected](screenshots/statistics.png)

The green fields are active. ANOVA and Friedman use one outcome. PCA, MFA and clustering accept several. Automatic selection checks data coverage and variation. It cannot decide which outcome answers your research question. Remove administrative codes, duplicated measurements and unwanted recording-quality variables before calculation.

| Method | When and how to use it |
| --- | --- |
| Repeated measures ANOVA | Compare one numeric outcome across at least two conditions measured on the same participants. Review the omnibus test, Greenhouse–Geisser correction, effect size and Holm-adjusted pairs. |
| Friedman + Wilcoxon | Compare within-participant ranks across three or more conditions. Select one outcome and review Kendall’s W and adjusted paired comparisons. |
| PCA | Select at least two varying measurements to explore shared variation. Review the map, variance and axes. Choose **Product means** for a balanced product comparison. |
| MFA | Compare at least two quantitative groups. Built-in gaze attributes use Recording, Fixation and Attention. Prefix custom columns with group names and two underscores as in the example. Review the scaling and partial scores. |
| Cluster analysis | Select two or more varying attributes. Group recordings, participant means or product means. Keep **Clusters** on **Auto** or enter a count. Inspect the dendrogram, **Members**, **Profiles** and **Fit**. |

Paired tests require at least three complete participants and one row per participant and condition. Resolve duplicate attempts first. Check assumptions and exposure times before interpreting differences. PCA, MFA and clustering are exploratory. Means use participants with complete measurements across conditions.

Clustering uses Ward’s method and Euclidean distances on standardised attributes. Auto compares feasible counts from 2 to 8 and selects the highest mean silhouette. Values near 1 suggest good separation, near 0 indicate overlap and negative values suggest a closer neighbouring group. Singletons receive zero. Check for very small groups and redundant measures. Auto can partition weakly separated data. The limit is 3,000 observations. **Save statistics** includes the full dendrogram as an SVG.

### Read the statistical output

The examples below use **example-ratings.csv**. They demonstrate the controls and do not describe real participant behaviour.

#### Repeated measures ANOVA

![ANOVA omnibus result with eight complete participants](screenshots/anova.png)

Choose **sensory__liking** and click **Calculate**. In **Included**, each row is one matched participant. The example gives F(3, 21) = 30.21. Scroll horizontally in **Omnibus** for the Greenhouse–Geisser adjusted p-value and partial eta squared. **Descriptives** shows each product’s mean and spread. In **Pairs**, the difference is A minus B. Use **p_Holm** for adjusted comparisons within this outcome. The 95% difference intervals are unadjusted.

#### Friedman and Wilcoxon

![Friedman output showing the omnibus test and agreement statistic](screenshots/friedman.png)

Keep liking selected and switch to **Friedman + Wilcoxon**. **Omnibus** displays the rank test and Kendall’s W. Inspect **Pairs** for paired Wilcoxon results and median differences. Choose the method based on the design and assumptions before examining the p-values.

#### Principal component analysis (PCA)

![PCA map of standardised ratings and gaze attributes grouped by product colour](screenshots/pca.png)

Select all four attributes and leave **Product means** unchecked. Each dot is a participant–product observation. **Variance** reports how much variation each component captures. Use **Axes** to see how measurements contribute and **Scores** to identify observations. Nearby points are similar in the displayed dimensions. Other dimensions may still distinguish them.

#### Multiple factor analysis (MFA)

![MFA map with separate sensory and gaze attribute blocks](screenshots/mfa.png)

Choose **MFA** with the same four attributes. The double underscore separates the group from the measurement. Check **Scaling** for the sensory and gaze group weights. Each group is scaled using its first eigenvalue. Compare the partial score tables with **Scores** to see whether the two groups place an observation similarly. The first two axes explain about 48.7% and 29.9% in this example.

#### Hierarchical cluster analysis

![Ward dendrogram for eight example participants with three colour-coded clusters](screenshots/clusters.png)

Select **Participant means** and leave **Clusters** on **Auto**. The example chooses three groups with a mean silhouette near 0.287. The smallest group contains two participants. Separation is modest. Try two groups manually and compare **Fit** and **Profiles**. Read the tree from the labelled tips on the right towards the left. A larger joining distance indicates a later merge. Cluster numbers identify groups and have no ranking.

## 6. Export

Choose the bundle and select a destination. Each export creates a timestamped folder with settings and a PDF summary. The original recordings stay unchanged.

| Button | Prerequisite and output |
| --- | --- |
| **Export recording** | Open a recording for processed gaze, quality measures, fixation candidates, AOI mapping and ray diagnostics. |
| **Export frame** | Pause a paired recording with projected data. Save the original frame, overlays, heatmap, density matrix, projected points and available polygon checks. |
| **Export group** | Run Results first. Save comparison tables, contributors, exclusions and a maps folder with labelled PNGs, numerical grids and point coordinates. |

Statistical outputs have their own **Save statistics** button. Exports can contain participant identifiers, input data and video frames. Review them before sharing.

In the **maps** folder, `map_summary.csv` links each map number to its condition, projection, contributor counts and mean coordinates. The `_people.csv` files contain projected counts and participant means. The `_events.csv` files contain event centres and visible sample counts when available. Coordinates run from 0 to 1 from the top left. The two density matrices use 640 columns and 360 rows. Minimum N applies to the projected gaze count for each map. If no candidate projects, the software omits the fixation grid and fixation-only figures. Review identifiers and any static-scene images before sharing your exports.

![Export panel for recording, frame and group bundles](screenshots/export.png)

### Find the right file

| Question | File to open |
| --- | --- |
| Which samples and events contributed? | Recording bundle → `gaze.csv`, `fixations.csv`, `items.csv` |
| Which AOIs were visited and in what sequence? | Recording bundle → `dwell.csv` and `transitions.csv`. Use `sensitivity.csv` to compare fixation settings. |
| Was a point inside the traced item? | Frame bundle → `validation.csv`. Compare `original.png`, `overlay.png` and `visible.png`. |
| How can I analyse the heatmap numerically? | Look for `density.csv` when sufficient samples are available. The frame overlay and group viewport have different coordinate spaces. |
| Which settings produced these results? | Keep `settings.json` with the exported tables and report. Statistics separately saves `input.csv`, result tables and, when applicable, `map.png` or `dendrogram.svg`. |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No recordings found | Check the filename pattern or use **Map Unity CSV**. Verify the timestamp units and starred columns. |
| Video plays without overlays | Confirm frame metadata, video dimensions, timing, shared coordinates and a valid direction or hit. Check the status message before interpreting a blank frame. |
| No Group maps tab | Check the selected session and block. Review **Issues**, **Viewport** and Minimum N. The synthetic study has camera metadata only for Block A. |
| A paired test is unavailable | Select comparable blocks for the same participants. A single block cannot support a repeated condition comparison. Check missing values and duplicate attempts. |
| MFA reports one group | Select varying attributes from two groups. For custom CSVs check both prefixes and the two underscores. |
| Empty or constant attribute | Inspect the exact item label and exposure window. A participant who never saw a product should not automatically receive a zero score. |
| Results look unchanged | Run analysis again after changing filters. Choose **Use gaze results** if a separate ratings CSV is still active, then recalculate. |

[MATE Digital Sensory Science Research Group](https://linktr.ee/matedigitalsensorylab) · [ImmersEYE Unity project](https://github.com/MATESensoryVR/ImmersEYE)
