# ImmersEYE Analysis

Analyse eye-tracking CSV files exported by Unity on a Mac or Windows PC. This desktop app works with the ImmersEYE study and compatible exports from other Unity projects, including HTC VIVE Focus Vision studies. You can analyse recorded data without opening Unity or connecting a headset.

**[Download the desktop app for macOS or Windows](https://github.com/MATESensoryVR/ImmersEYE/releases/tag/analysis-v2.1.3rc1)** · Version 2.1.3rc1 · Research preview

## Install and start

Choose the ZIP for your computer under **Assets**. The GitHub source archives contain the Unity project. The two desktop ZIPs include their own runtime.

| Computer | Steps |
| --- | --- |
| Apple Silicon Mac, macOS 14 or newer | Extract the macOS ZIP. Move **ImmersEYE.app** to Applications and open it. This build is ad hoc signed and has no Apple notarisation. If macOS blocks it, consult your administrator. |
| Windows x64 | Extract the entire Windows ZIP into a permanent writable folder such as Documents. Open the **ImmersEYE** folder and double-click **ImmersEYE.cmd**. Optionally run **Create desktop shortcut.cmd** to add the MATE DSS icon. Moving the folder requires recreating the shortcut. |

The Windows package is unsigned and has been archive-checked on macOS. Testing on a Windows machine is pending. Run **Diagnose.cmd** if startup fails. Logs are in `%LOCALAPPDATA%/ImmersEYE` on Windows and `~/Library/Logs/ImmersEYE` on macOS.

## First analysis

1. Open **Recordings** and import your CSV files. Choose **Map Unity CSV** if your columns use different names.
2. Open **Results**, select one session, leave the block filter at **All** and click **Run analysis**.
3. Check **Quality**, **Issues** and **Items** before interpreting the measurements.
4. Choose **Export → Export group** for the results bundle. For statistical tables, use **Statistics → Save statistics**.

The six toolbar buttons move between sections on one page. Video is optional for numerical analysis.

## 1. Home

Check the participant, recording, video and block counts against your study plan. **Import gaze** opens the study folder picker. **Add videos** matches observer recordings. **Analyse** runs the current Results settings after import. Click the MATE DSS logo to visit the research group’s website.

## 2. Recordings

Use this section to check file matches and open one participant’s recording.

- **Study / gaze folder** scans a standard study folder. **Individual CSV** opens a single standard file. After adding files to a folder, choose **Rescan**.
- **Map Unity CSV** accepts one or more files sharing a header, with one recording per file. Match participant ID, session ID, condition or product, timestamp, gaze validity and the three gaze direction components. Set the timestamp units. Validity accepts true/false or 1/0. Map available hit-object and area of interest (AOI) fields to preserve Unity’s labels.
- **MP4 folder** searches for videos. Use **Attach MP4** for a selected recording. Where available, keep the same filename stem for the gaze CSV, MP4 and `.frames.csv` camera metadata. Confirm world coordinates and the shared unscaled time basis only when supported by the recorder.
- Search for the participant, select a row and click **Open selected**. Check any timing or missing-file warnings before using overlays.

## 3. Visualizer

Inspect where gaze samples fall in a recording. Use **Play**, **Pause** and the frame slider. **Expand viewer** opens a resizable window with **Full screen**. Choose **Return to dashboard** or press Escape to return.

- **Layers** controls gaze, heatmap, fixations, scanpath and labels. For a static item, select **World hits**, filter by `hit_object_name` and choose the object. Set the time window to **Current frame** for an instantaneous check. Use **Focus on gaze** to zoom and **Full frame** to reset.
- **AOI check** compares projected points with a visible boundary. Pause, select an object, hide overlays, click **Draw polygon**, mark the corners and finish. Review the inside and outside counts. **Clear polygon** lets you trace again.
- **I-VT** identifies candidate fixations from gaze velocity. Set speed, minimum duration and maximum gap, then choose **Apply to recording**. Run Results again to update group measurements.

Unity supplies the object and AOI assignments. A child mesh can belong to a larger parent AOI. An absent hit stays unknown. Projection needs matching camera metadata and timing. A polygon check alone cannot establish tracking accuracy. Moving items require synchronised poses or per-frame masks.

## 4. Results

Compare participants and conditions. Leave participant IDs blank for everyone or enter comma-separated IDs. Choose a session and block, then optionally set an elapsed time window and an exact item or AOI filter. Choose equal participant weighting or sample weighting for the density map. Click **Run analysis** after changing filters.

| Tab | What to check |
| --- | --- |
| Quality and Issues | Eligible gaze, missing recordings and exclusions. Missing exposure does not imply zero attention. |
| Recordings and Participants | Per-recording and participant summaries. Check duration and sampling rate before comparing counts. |
| Items and Allocation | Use Items for the specific object hit and its recorded AOI. Allocation pools by assigned AOI name. Identical item names and IDs cannot be separated retrospectively. |
| Fixations | Review candidate events. A selected event can include time outside the filter when only part of it intersects the selection. |
| Density | Select one session and one block with compatible viewport data. The group heatmap uses normalised viewport coordinates across recordings. |

For a specific item, filter by `hit_object_name` and enter its exact Unity name. Compare `selected_share` (fraction of eligible samples), `selected_contiguous_s` (adjacent selected intervals within the gap threshold) and `selected_first_gaze_s` (time from the first finite timestamp).

## 5. Statistics

**Use gaze results** loads the latest comparison. Opening Statistics with imported recordings and no results starts analysis using the current filters. For ratings, click **Load ratings CSV**. Supply one row per participant and condition. Use `product` or `block_name` for the condition column. Match ratings and gaze in the same table before import if you want to analyse them together.

Example header for a combined table

```csv
participant_id,product,sensory__liking,sensory__sweetness,gaze__dwell,gaze__latency
```

Choose a method. **Auto-detect attributes** suggests populated, varying fields. Review the selection against your research question. Click fields to change them or choose **Clear** and select manually. Hover over a field for its original header. Click **Calculate**, review the excluded rows and choose **Save statistics** to save inputs, settings, tables and any map or tree.

| Method | When and how to use it |
| --- | --- |
| Repeated measures ANOVA | Compare one numeric outcome across at least two conditions measured on the same participants. Review the omnibus test, Greenhouse–Geisser correction, effect size and Holm-adjusted pairs. |
| Friedman + Wilcoxon | Compare within-participant ranks across three or more conditions. Select one outcome and review Kendall’s W and adjusted paired comparisons. |
| PCA | Select at least two varying measurements to explore shared variation. Review the map, variance and axes. Choose **Product means** for a balanced product comparison. |
| MFA | Compare at least two quantitative groups. Built-in gaze attributes use Recording, Fixation and Attention. Prefix custom columns with group names and two underscores as in the example. Review the scaling and partial scores. |
| Cluster analysis | Select two or more varying attributes. Group recordings, participant means or product means. Keep **Clusters** on **Auto** or enter a count. Inspect the dendrogram, **Members**, **Profiles** and **Fit**. |

Paired tests require at least three complete participants and one row per participant and condition. Resolve duplicate attempts first. Check assumptions and exposure times before interpreting differences. PCA, MFA and clustering are exploratory. Means use participants with complete measurements across conditions.

Clustering uses Ward’s method and Euclidean distances on standardised attributes. Auto compares feasible counts from 2 to 8 and selects the highest mean silhouette. Values near 1 suggest good separation, near 0 indicate overlap and negative values suggest a closer neighbouring group. Singletons receive zero. Check for very small groups and redundant measures. Auto can partition weakly separated data. The limit is 3,000 observations. **Save statistics** includes the full dendrogram as an SVG.

## 6. Export

Choose the bundle and select a destination. Each export creates a timestamped folder with settings and a PDF summary. The original recordings stay unchanged.

| Button | Prerequisite and output |
| --- | --- |
| **Export recording** | Open a recording for processed gaze, quality measures, fixation candidates, AOI mapping and ray diagnostics. |
| **Export frame** | Pause a paired recording with projected data. Save the original frame, overlays, heatmap, density matrix, projected points and available polygon checks. |
| **Export group** | Run Results first. Save the latest comparison tables, contributors, exclusions and available viewport density. |

Statistical outputs have their own **Save statistics** button. Exports can contain participant identifiers, input data and video frames. Review them before sharing.

[MATE Digital Sensory Science Research Group](https://linktr.ee/matedigitalsensorylab) · [ImmersEYE Unity project](https://github.com/MATESensoryVR/ImmersEYE)
