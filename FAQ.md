# Frequently Asked Questions

## Annotation

### Why doesn't box-select work on the plot?

Box-select relies on invisible scatter points rendered on top of each signal line. These points have zero size and full transparency — they exist solely to enable index-based hit testing, which Bokeh's line glyphs don't support natively. If the scatter points aren't rendering (e.g., due to a stale browser cache), try a hard refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`).

### Can I annotate without selecting a time range?

Yes. File-level review flags (Segment, Scoring, Review) can be toggled without a box-select. These create annotation rows with `NaT` timestamps, representing a flag on the entire file rather than a specific time window.

### What do the flag patterns mean?

| Flag | Hatch Pattern | Meaning |
|------|--------------|---------|
| Segment | Diagonal stripes | Segment-level issue flagged |
| Scoring | Dots | Scoring-level issue flagged |
| Review | Checkerboard | Needs further review |

Flags can be combined on a single annotation.

### What are the annotation activity types?

| Activity | Color | Description |
|----------|-------|-------------|
| Chair Stand | Cyan | Lower-extremity strength test |
| TUG (Timed Up and Go) | Magenta | Functional mobility test |
| 3-Meter Walk | Green | Gait speed assessment |
| 6-Minute Walk | Yellow | Aerobic capacity test |

## Data & Performance

### Why does the plot look slightly different from my raw data?

The tool uses **LTTB (Largest Triangle Three Buckets)** downsampling to reduce 500K+ data points to ~10,000 for the main plot and ~2,000 for the minimap. LTTB preserves the visual shape of the signal — peaks, valleys, and trends are retained — but individual samples may be omitted in flat regions.

If the `lttbc` C extension is not installed, the tool falls back to uniform strided sampling (every Nth sample). The visual difference is negligible at display resolution.

### Why are my files assigned to different annotators than I expected?

File-to-annotator assignment uses a **fixed random seed** (`np.random.default_rng(2020)`) to ensure the same mapping across server restarts. The annotator list is shuffled deterministically, then files are distributed round-robin.

If the annotator list changes (users added or removed), the mapping will shift for all files. This is by design — it keeps distribution even.

### What happens if a file is empty or corrupt?

The tool displays a notification ("File '...' is empty or could not be loaded") and automatically advances to the next file in your list.

## Server & Deployment

### Can multiple users annotate the same file?

Files are assigned to one annotator each, but admins can use the **Impersonate** dropdown to view or annotate on behalf of any user. Each user's annotations are saved to a separate Excel file (`annotations_<username>.xlsx`), so there's no conflict.

### Does the server need to stay running for annotations to persist?

Annotations are saved to Excel files on disk when you click **Export**. They persist across server restarts. However, unsaved annotations (not yet exported) will be lost if the server stops.

### What time format does the tool use?

All timestamps are displayed as `Jun 01 2005 01:33 PM` (format: `%b %d %Y %I:%M %p`). The Anchor Time input expects this exact format.
