# rENM.ai 0.2.0.9000

# rENM.ai 0.2.0
* The REPRODUCIBILITY statement says percentages can move by up to about
  20 points, re-measured on 50 runs of the corrected code (was 10 to 30).
* `render_ai_docx()` gains `narrative` (default `TRUE`). `rENM()` passes
  `FALSE` for a coversheet, which skips the prose, region and truncation
  checks. The region check reported both map headings as missing from
  every coversheet.
* The AI package no longer carries the two GeoTIFFs. The narrative takes
  where trends lie from the Regions CSVs that `find_trend_percentages()`
  now writes: the positive share and median in each ninth of the extent.
  Reading the rasters itself, ChatGPT placed the strongest declines in the
  west, missing the southeast, and inverted the change trend's central
  belt. Both prompts require the regions with the lowest and highest
  positive share to be named, and `render_ai_docx()` warns when either is
  missing. On CASP, three ChatGPT narratives and one Claude narrative all
  described both maps correctly.
* Which axes of the centroid shift are statistically supported is now
  decided in R from the two regression summaries and supplied as a sentence
  the model must copy. `render_ai_docx()` stops if it is altered. ChatGPT
  had reported a supported northward shift and, in the same paragraph,
  called the whole displacement indistinguishable from no change.
* `assemble_ai_package()` rebuilds the staging folder and zip from scratch.
  `zip()` adds to an existing archive, so a file dropped from `files` stayed
  in the package.
* Both prompts take the pace of decline only from the hot-spot figures and
  name the state with the largest hot-spot area. Claude had called declines
  in the southeast easing by reading the trend and change-trend maps
  together, while south Texas held the largest hot-spot area of any state.

* `submit_to_claude()` saves its raw API response, `debug_resp.rds`, in
  `Summaries/claude/` beside the prompt and package rather than at the top
  of the run folder, and deletes it once the DOCX has been downloaded. It
  exists for `submit_to_claude_diag()` when no DOCX comes back, and in that
  case it is kept. The parsed response is still returned as `response`, and
  `debug_rds` is `NA` when the file has been removed.

* `submit_to_claude()` now defaults to `claude-opus-5-5`, the current Opus,
  which costs 20 percent less per token than `claude-opus-5`. Effort is set
  explicitly (new `effort` argument, default `"medium"`), because the API
  default differs between the two models. The request opts into server-side
  refusal fallback (`fallbacks = "default"`), so a safety-classifier false
  positive re-runs on another model rather than costing the narrative, and a
  refusal that no fallback accepts now stops with a message naming its
  category instead of surfacing as "no DOCX found". The logged cost uses
  per-model list prices; a model without one logs NA rather than a cost at
  another model's rates. On CASP the Opus 5 path read 360,000 to 420,000
  input tokens, about $2.50 a narrative.
* Both prompts now forbid repeating a figure or a finding within a
  paragraph and printing a heading twice, and say the boundary paragraph's
  "Both zones are majority positive" sentence replaces the zone-by-zone
  description rather than following it. ChatGPT had repeated a pair of
  percentages two sentences apart and printed two headings twice.
* Both prompts forbid presenting the range-wide balance of the change trend
  as a finding, in the change-trend paragraph and in the interpretation:
  across seeds it reversed for five of six species.
* The prose check (`render_ai_docx()`, which warns) now also flags a
  paragraph or heading repeated back to back, a heading repeated as the
  first line of its own paragraph, the same decimal figure twice in one
  paragraph, and two agreeing majority statements joined by "and". On the
  four CASP test narratives it flagged both ChatGPT narratives, each for the
  faults a reader had found, and nothing in either Claude narrative or in
  the shipped pilot narratives.

* The state paragraph's instructions no longer contradict each other. One
  rule asked for range figures for the top three states and said to mention
  no other state, another asked for hot spot figures for the top four, and
  the self-check repeated "only top 3" and forbade naming a state with no
  hot spot area. ChatGPT resolved the conflict differently on each CASP run:
  once by dropping the hot spot figures, once by reporting Nebraska, sixth
  by range share, in place of Colorado. The prompts now say to rank by
  `range_pct` (the file is alphabetical), give range figures for the top
  three and hot spot figures for the top four, say so plainly if one of the
  four has none, and name no other state.

* The fixed-text check now treats typographic and straight quotes and
  apostrophes as the same. A Claude narrative, complete and correct, was
  rejected because it set the title in the framework citation in curly
  quotes, and the coversheet replaced it. Every other character must still
  match, so the trailing periods the check was written to catch still fail
  it.
* `render_ai_docx()` messages no longer tell the user to re-run
  `submit_to_chatgpt()` on every failure, including Claude runs. The
  function is not told which provider wrote the document, so they now name
  both.

* The REPRODUCIBILITY statement's second paragraph now describes what
  varies between seeds, not only range-wide and per-state figures. It says
  results vary between seeds and finer detail varies more; that the
  direction of the range-wide trend and of the centroid shift usually
  reproduce, but percentages can move by 10 to 30 points and where trends
  are weak the majority direction itself can change; that the change trend,
  per-state figures and hot spot locations are less stable still; and that
  the variables named are one of several sets that fit about equally well.
  The basis is 35 seeded runs of six species (CASP x10; GRRO, EAME, PIJA,
  GRWA, GRVI x5). The extent's positive share moved 10 to 31 points across
  seeds, and its majority sign changed for PIJA (1 of 5 runs positive) and
  EAME (4 of 5); the change trend's majority sign changed in five species;
  centroid bearings held in every species; hot-spot maps from two seeds
  overlapped by 0.16 to 0.38 (Jaccard). An earlier draft, based on CASP
  alone, said range-wide figures reproduce closely, which the other species
  contradicted. Measured through LibreOffice on the CASP, EAME and GRRO
  pilot pages, the provider page closes about two lines above its bottom
  margin, with either provider's model name, and the coversheet stays on
  one page.
* The Variable Profile paragraph of both prompts no longer asks for a
  statement about variables with statistically significant contribution
  trends, and forbids singling one out: across 35 seeded runs such trends
  almost never recurred at another seed.

* The Environmental Structure section of both prompts now asks for the
  variable profile to be described as climate gradients rather than a
  ranking of variables, with one sentence saying another run could select
  different variables from the same gradients. A trend in one variable's
  contribution may not be presented as evidence that the factor itself
  became more or less important, and the interpretation paragraph may not
  attribute a mechanism to a single variable or argue from a variable's
  absence. Runs at different seeds agree on gradients far more than on
  variables, so a narrative built on individual variables describes the
  seed as much as the species.

* Both prompts no longer call a positive change trend "acceleration" and a
  negative one "deceleration". Hot spots are declines that are steepening,
  which carry a negative change trend, so under the old labels a narrative
  would place every hot spot in an area it had just described as
  decelerating. Paragraph 2 now defines the sign directly, forbids the two
  words, and is headed "Range-wide Suitability Change Trend". The hot-spot
  definition sentence is unchanged; with the corrected mask in
  `rENM.analysis::find_hot_spots()` it now describes what is mapped. Both
  prompt headers are dated 2026.10.01.

* Both prompts now describe the two median-slope columns in the boundary
  statistics file and forbid calling a zone between 45 and 55 percent
  positive "majority positive" or "majority negative", requiring instead
  that it be reported as showing no detectable directional trend. A shipped
  narrative had described a ring at 50.88 percent, median slope -3e-07, as
  majority positive. The threshold is supplied rather than left to judgement,
  as with every other numeric rule in these prompts.
* The verbatim check compares by equality rather than containment, and now
  covers every supplied block on the opening page rather than the
  reproducibility text alone: the section headings, the eight figure
  entries, the reproducibility heading and paragraphs, and the framework
  citation. The first version asked whether the document contained the
  expected string, so it accepted anything appended to it. On its second
  live run a model returned all twelve of these with a trailing period
  added, including a citation heading reading "... see:.", and every one
  passed. The figure list, citation and headings now come from three
  internal helpers used both to render the coversheet and to check a
  provider's copy, so the two cannot be transcriptions of each other. Both
  prompts also forbid adding punctuation to a heading or list entry.
* Every report's opening page now carries a REPRODUCIBILITY section, placed
  between the figure list and the citation so the citation and closing
  timestamp stay together as a colophon. It states that the report is one
  realization of a stochastic pipeline, names the seed, says a fixed seed
  makes a run repeatable without making any figure more certain, and
  distinguishes range-wide figures, which reproduce closely, from per-state
  figures for states holding few raster cells, which do not. The manual
  said this in Appendix E, but nobody holding a PDF report has the manual.
* The section is generated by one internal helper and reproduced verbatim
  on both paths, never composed by a model. It makes claims about the
  software -- how the seed is applied, what determinism depends on, which
  figures are stable -- that a model cannot check against anything in its
  context, so a paraphrase would be a false statement about the pipeline
  rather than a rewording. `assemble_coversheet()` renders it directly;
  `submit_to_chatgpt()` and `submit_to_claude()` substitute it into the
  prompt as a `<reproducibility>` block to copy; `render_ai_docx()` verifies
  it came back intact and stops if it did not, on the same reasoning as the
  placeholder check. Whitespace is normalized before that comparison,
  because Word reflows runs within a paragraph; nothing else is.
  The seed is recovered from the `Seed used` lines in the run log and used
  only when every line agrees, so a log holding runs at different seeds
  yields no number and the sentence names a fixed seed without giving a
  value rather than asserting one that was not verified.
  When the multi-run tier lands, the helper returns the aggregate wording
  and both paths follow without either being edited.
* The coversheet matched the AI narrative on colors but not on fonts or page
  setup, and the two are meant to be interchangeable front matter for the
  same report. Three differences, all now resolved by matching the narrative:
  the fonts were inverted, Cambria headings over Calibri body against the
  narrative's Calibri headings over Cambria body -- python-docx's default
  template sets majorFont to Calibri and minorFont to Cambria, which is the
  opposite of what this code assumed; the page was A4, officer's default,
  against the narrative's US Letter; and the margins were 1 inch all round
  against the narrative's 1.25 inch sides. The page size mismatch was
  invisible in assembled reports because `assemble_final_report()` normalizes
  with cpdf `-scale-to-fit`, but that scaled the coversheet down about six
  percent, so its text rendered a size smaller than the same text on the
  narrative's pages. Found by comparing rendered output rather than code.
* INCLUDED FIGURES is now a tight bulleted list rather than eight spaced
  body paragraphs, on the coversheet and in both prompts. On the provider
  path that list shares the narrative's final page with the AI disclosure,
  the new reproducibility block and the citation, and at body spacing the
  eight gaps alone cost about five lines -- enough to push the closing
  timestamp onto a page of its own, which is the orphan the prompt's page
  break section already warns about. Measured on a rendered report rather
  than estimated: the last page is fixed boilerplate in every run, varying
  only in the model name and the timestamp, so what fits once fits always.
  The reproducibility wording was also trimmed, so the page still closes if
  a model ignores the list styling and falls back to spaced paragraphs.
* `.docx_paragraph_text()` returned raw XML instead of text for any
  paragraph carrying a border. The run element was matched with
  `<w:t[^>]*>`, which also matches `<w:top>`, `<w:tabs>` and `<w:tblPr>`;
  the non-greedy tail then ran from that false opening to the first real
  `</w:t>`, swallowing the paragraph's whole property block as if it were
  text. Every officer-written coversheet has such a paragraph, its ruled
  title, so on that path the truncation check in `.check_docx_paragraphs()`
  was inspecting XML, and no XML fragment ends in terminal punctuation.
  Found while verifying the new section against a generated coversheet.
  The narrative path was unaffected, which is why it went unnoticed.
* Both provider prompts described the state-level positive and negative
  figures as "percentages of range area". `create_state_trend_analysis()`
  now takes them over the part of the state's range carrying trend data,
  so the description is updated to say so. The prompt does not ask the
  model to report these figures, so no shipped narrative was wrong; the
  description is corrected to keep the file's stated convention matching
  the file. The claude and chatgpt prompts carry identical wording.
* Replaced four non-ASCII characters in R source with `\uXXXX` escapes, which
  `R CMD check` reported as a WARNING and which halted `devtools::check()`.
  Three were inside string literals and so were the ones flagged: an en dash
  in the coversheet's `1980-2024` title line, and a right curly quote and a
  Unicode minus sign inside regular expressions in
  `.check_docx_paragraphs()` and `.check_docx_prose()`. The fourth was an
  arrow in a comment, which the check tolerates; it was replaced anyway so
  the package carries no non-ASCII at all. Behavior is unchanged, since R
  converts each escape to the same character at parse time; the two affected
  regexes were confirmed to still match a curly close-quote and both the
  Unicode minus and an ASCII hyphen.
* Added `assemble_coversheet()`, which builds the
  `<alpha_code>-Suitability-Trend-Analysis.docx` page without calling a
  language model: title block, the included-figures list, the framework
  citation, and a timestamp, nothing else. `rENM()` calls it when `ai =
  NULL` and as the fallback when `submit_to_chatgpt()` or
  `submit_to_claude()` fails, so a report without AI assistance still gets
  a title page. Colors, fonts, and sizes are set directly with
  `officer::fp_text()`/`fp_par()` to match python-docx's default theme, the
  one `submit_to_chatgpt()`/`submit_to_claude()` render into, rather than
  relying on named Word styles that could drift from it.
* Narrative prompts — the boundary paragraph's majority-status requirement
  produced slot-filled prose in three of six reports: "the interior is
  majority negative, while the ring is majority negative" joined two agreeing
  statements with a contrastive conjunction, "both zones are majority
  positive and positive, respectively" is not English, and one report gave
  "a difference of -18.53 percentage points" where the other five gave
  unsigned magnitudes. The instruction now supplies the phrasing for each
  case, requires the difference as an unsigned magnitude with a direction
  word, and forbids the two constructions by name. The numbers were correct
  throughout; this is wording only.
* Narrative prompts — expanded the style section. The narrative is assembled
  in Python, which makes it easy to satisfy every content rule and still read
  as though a machine wrote it. The prompt now says so, forbids contrastive
  conjunctions between agreeing clauses, stray "respectively", visible
  template seams and repeated sentence frames, and requires the model to read
  each paragraph back as prose before saving.
* `render_ai_docx()` — added `.check_docx_prose()`, which warns on the three
  constructions above. Not a general judge of writing, which no regular
  expression can be; it exists so a fault already seen cannot return
  unnoticed. Verified against the exact sentences that shipped: three of
  three caught, none of four correct sentences flagged.
* `render_ai_docx()` — now stops when the narrative contains an unsubstituted
  placeholder, via a new `.check_docx_placeholders()`. The model assembles the
  text in Python; a string built with a brace placeholder but without the `f`
  prefix writes the placeholder into the document. Three of six reports
  carried one: `{ring_phrase}`, `{neg_area} km²`, `{fmt(hot_int)}%`,
  `{fmt(ring_pos)}%`. Two stand where a figure belongs, so those reports were
  missing data, not merely reading oddly. Nothing in the prompt can prevent
  this reliably, because the model cannot see its own rendered output; the
  prompt gains a validation item, but the check on the returned document is
  what actually catches it. It stops rather than warns: a warning scrolls
  past in an unattended batch, which is how three of six shipped with one.
  The truncation check still only warns, since that report is readable. The paragraph-text extraction is now shared
  between this check and the truncation check.
* Narrative prompts — corrected the boundary interpretation guidance, which
  overstated what the comparison shows. The prompt told the model that a ring
  less positive than the interior "indicates the surrounding zone is
  deteriorating faster than the occupied range". That is false whenever the
  ring is itself majority positive, as Cassin's Sparrow's is at 57.23%, and
  the model was following the instruction faithfully. The guidance now
  separates a ring that is less positive but still improving from one that is
  actually declining, and the descriptive paragraph must state which side of
  50% each zone falls on so "less positive" cannot be read as "declining".
* Narrative prompts — two constraints added to the interpretation paragraph.
  The ring is a fixed 250 km collar rather than a map of habitat, and much of
  it may be unusable for reasons unrelated to climate, so no claim of range
  expansion or contraction may rest on the boundary comparison alone. And the
  size of the interior-to-ring difference has no established cross-species
  reference yet, so it is reported and given a direction but not called large
  or small. Validation checks both.
* Narrative prompts — paragraph 1 must now state `valid_area_km2` as its own
  figure whenever it differs from `extent_area_km2`. Greater Roadrunner was
  the first species whose extent carries no-data cells, its range reaching
  the Pacific while MERRAclim is land-only, and its report gave an extent of
  7,585,669.87 km² and then percentages over a denominator of 5,761,688.63
  km² that appeared nowhere in the document. The conditional wording about
  which denominator to name was already correct; this adds the number beside
  it so the arithmetic can be checked.
* Narrative prompts — the closing timestamp line is now specified as the
  final body paragraph, with page headers and footers ruled out explicitly.
  The instruction read "write the following line at the bottom of the page",
  which Claude reasonably implemented as a Word footer, so the line repeated
  on all four pages. ChatGPT had read the same wording as the last line of
  the last page. Wording that two models read two ways is the prompt's fault,
  not either model's. Validation now checks the line appears exactly once and
  is not in a header or footer.
* `submit_to_claude()` — corrected the code execution tool version, the beta
  header, and the default model. The request declared
  `code_execution_20250825` while the retrieval scanned for
  `bash_code_execution_tool_result`, which only the current
  `code_execution_20260521` returns; the older tool returns the bare
  `code_execution_tool_result`, so the file-id scan could never have matched.
  The `anthropic-beta` header still named `files-api-2025-04-14`, a beta the
  Files API left some time ago. The default model moves from
  `claude-sonnet-4-6` to `claude-opus-5`, and the cost estimate and
  documentation move with it. `claude-sonnet-4-6` was both
  previous-generation and dearer than `claude-sonnet-5`, so nothing was
  gained by keeping it; the docs now say so. None of this had been exercised,
  since the function has never run in the pipeline.
* Narrative prompts — the page break before AI-ASSISTED INTERPRETATION is now
  set with `page_break_before` on the heading itself, rather than by adding an
  empty paragraph that holds a break. An empty paragraph falls onto a page of
  its own whenever the preceding text happens to fill its page, and its break
  then pushes the section to the page after, leaving a blank page in the
  assembled report. Whether it happened depended on how the prose fell, so it
  appeared once the paragraph limits changed.
* `render_ai_docx()` — now checks the retrieved narrative for paragraphs that
  end without terminal punctuation and warns, naming each one. A paragraph
  sliced at the word cap passes every check the model performs on itself, so
  the only reliable place to catch it is the document once it is in hand.
  Headings, title lines and the figure list end without punctuation
  legitimately, so only paragraphs of 25 words or more are examined, and a
  paragraph ending in a bare URL is treated as complete. Implemented in
  `.check_docx_paragraphs()`, which reads the paragraph text straight out of
  the `.docx` with no new dependency. The PDF still renders; the warning
  reports rather than blocks.
* Narrative prompts — raised the cap on paragraphs 1 and 2 of CLIMATIC
  SUITABILITY from 125 to 150 words, matching the interpretation paragraphs.
  Each now carries six figures read from its CSV, roughly forty words of
  formatted numerals, and the old cap left no room to report them in whole
  sentences. This is the cause of the truncation; forbidding the truncation
  alone would have left the model writing against a budget it could not meet.
* Narrative prompts — removed the trend classification thresholds and the
  raster area-computation instructions from AREA COMPUTATION RULES. The
  thresholds defined a plus or minus 0.0001 "stable" band that exists
  nowhere in the pipeline: `find_trend_percentages()` and
  `find_boundary_trend_statistics()` classify on strict sign, and
  `find_hot_spots()` on `(A < 0) & (B > 0)`. Since the model still reads the
  rasters to describe where patterns lie, it could have drawn the map from a
  classification the reported figures never used. Replaced with the sign
  convention the pipeline actually applies. The computation instructions
  were both dead, every figure now coming from a CSV, and wrong, describing
  the whole-cell counting removed from `create_hot_spot_map()` for
  overshooting.
* Narrative prompts — paragraph control now forbids truncation explicitly.
  The instruction read "If > limit -> rewrite until valid", which the model
  satisfied by slicing the paragraph at the limit rather than rewriting it.
  Three paragraphs in the first report built on the new CSVs ended
  mid-sentence, each exactly 125 words, the standard limit. The figures the
  CSVs supply pushed those paragraphs over a cap they had previously
  cleared, so the behavior only surfaced once the numbers were correct. The
  prompt now states that slicing is not rewriting, that a paragraph ending
  mid-sentence fails even at a correct word count, and that whole sentences
  should be removed or combined to fit without dropping a required figure.
  Validation checks the last character of every paragraph.
* `submit_to_chatgpt()` — the container file listing is now paginated. The
  retrieval made a single unpaginated request and scanned only the first
  page. The container holds the uploaded bundle, everything the model
  unpacks from it, every intermediate written across the tool calls, and
  the document last, so a run that creates more files pushed the document
  off that page and it was never found. The response saved from one such
  failure shows `status: completed`, twenty `code_interpreter_call` items,
  and the model's own closing message linking the saved file. Nothing was
  wrong with the call. This is what made the step appear to fail at random,
  and the earlier note about designing around a nondeterministic service
  was wrong about the cause. Retrieval now pages to the end, prefers the
  exact filename the prompt requires, falls back to any `.docx`, and the
  failure warning lists the files actually seen in the container.
* `assemble_ai_package()` — added `Suitability-Trend-Percentages.csv` and
  `Suitability-Change-Trend-Percentages.csv` to the default file list, and
  the narrative prompts now take every area and percentage in the first two
  paragraphs from them. Those two paragraphs were the only ones with no CSV
  to read, so the model computed them from the GeoTIFFs, and it did so
  unreliably: two runs on the same raster a day apart reported positive
  trend at 37.54% and then 46.35%, and the second reported every area as
  0.00 km² beside non-zero percentages. Everything drawn from a CSV was
  identical across both runs. The prompts now state that rasters describe
  where a pattern lies and never how much, require each percentage to name
  its denominator, and treat a zero area beside a non-zero percentage as a
  validation failure.
* Narrative prompts — tightened the top-three-states rule, which failed in
  both test runs. The hot-spot sentence listed four states, the fourth
  holding no hot spots at all. Naming a state with zero hot-spot area adds
  nothing.
* Narrative prompts — removed the REFERENCES section. The prompt asked for
  real citations and forbade fabrication in three places, and the first
  report produced under it cited Warren, Glor and Turelli (2008) to the
  wrong journal, volume and pages, alongside an entry that does not appear
  to exist. A model cannot verify a citation from inside the container, so
  the instruction was asking it to certify what it has no way to check. No
  claim in the narrative referred to any listed work, so the section
  supported nothing. The literature that does bear on the report, the
  derivation of the 250 km buffer, is cited in the methods appendix at the
  point the claim is made. Validation now checks that no bibliography
  appears anywhere in the document.
* Narrative prompts — added a statistical support rule governing every
  mention of centroid movement, including the interpretation paragraphs.
  Where the Bayesian credible interval includes zero, the displacement,
  bearing and velocity are still reported, but directional language is
  forbidden and a fixed qualifying construction is required. The first
  report stated both centroid regressions were not significant, then
  described a "directionally coherent shift... tracking northward
  displacement" two paragraphs later. Hedging keyed to a value in the data
  is checkable; hedging left to the model's judgment is not.
* `submit_to_chatgpt()`, `submit_to_claude()` — the model named in the
  AI-assisted interpretation disclosure is now substituted from the `model`
  argument through a `<model>` placeholder, rather than written into the
  prompt by hand. The two agreed at the time of writing, but `model` is an
  argument and the name was in a different file, so overriding the model
  would have left the report disclosing the wrong one. The disclosure now
  carries the model identifier exactly as requested, for example
  `gpt-5.1` rather than `GPT 5.1`.
* `submit_to_chatgpt()`, `submit_to_claude()` — the footer date and time are
  now substituted into the prompt by R, through a `<timestamp>` placeholder,
  rather than asked of the model. The prompt required a time zone and the
  model silently omitted it, and it was being asked to look up a time it
  has no access to.
* `submit_to_chatgpt()` — now warns when the call returns no document, and
  writes the raw response to `Summaries/chatgpt/<CODE>-response.json`. It
  previously returned normally in that case, so a call that consumed five
  minutes and real money looked like a success and surfaced two functions
  later as a missing file, with the response already discarded. The warning
  reports the response status, any incompleteness reason, the output item
  types and how many code-interpreter containers were found, which is
  enough to distinguish a truncated response from one where the model wrote
  prose without ever calling the tool that produces the file.
* Narrative prompts — dropped the framework version from the title-page
  footer, which now reads `(rENM Framework - day month year - hour:minutes
  time zone)`. It was written as a literal `0.2.0` and would have been
  wrong in every report produced after the next release.
* `assemble_ai_package()` — added
  `Suitability-Trend-Boundary-Statistics.csv` to the default file list. The
  boundary statistics were otherwise invisible to the narrative step, which
  would have described a report containing two rows it had never been told
  existed.
* Narrative prompts — corrected the state-analysis description, which still
  called the first column the state's area. It is the portion of the state
  lying inside the modeled extent, the mislabeling fixed in the tables but
  left live in the prompt.
* Narrative prompts — the modeled extent is now described as the bounding
  box of the GAP range buffered outward by 250 km, so a reader is not left
  to assume it is raw GAP range or occurrence-derived.
* Narrative prompts — areas and percentages are now taken from the CSVs
  wherever the CSVs provide them, rather than recomputed from rasters. The
  pipeline computes these with cell-coverage weighting; recomputation by
  whole-cell counting produced figures that disagreed with the tables in
  the same report, and was the method removed from `create_hot_spot_map()`
  for overshooting on small regions. Where computation is still required,
  the projection is EPSG:5070, matching the pipeline, rather than
  EPSG:6933.
* Narrative prompts — added a DATA RELIABILITY section. A statistic over
  many raster cells is stable and one over few is not, so range-wide
  figures may carry interpretation while small-range states may not be
  presented as evidence on their own.
* Narrative prompts — added a Range Boundary Dynamics paragraph covering
  the interior/ring comparison, with an explicit instruction never to sum
  or average the two zones.
* Narrative prompts — rewrote both interpretation paragraphs. They now ask
  for synthesis across findings rather than a summary of each in turn:
  whether centroid direction agrees with where the trends lie, whether the
  boundary comparison supports or contradicts a shifting range, and what
  the concentration of hot spots implies. A ring more positive than the
  interior suggests an advancing edge; less positive suggests the
  surroundings are deteriorating faster than the occupied range. Neither
  direction is assumed.
* Narrative prompts — removed the hardcoded page numbers from the included
  figures list. Those numbers were circular: the narrative is itself a
  section of the assembled report, so its own length determines where the
  later pages fall, and any number written into it is a guess that holds
  only while the generated prose happens to run the assumed length. The
  figure titles remain. A table of contents generated at assembly time,
  when pagination is actually known, would be the proper fix.
* Narrative prompts — the Claude prompt is now generated from the ChatGPT
  one, differing only in the header, the sandbox GeoTIFF instruction, and
  the model attribution. Keeping the scientific content identical is what
  makes running both models a useful cross-check, and two near-identical
  files maintained by hand would drift.

# rENM.ai 0.1.0
* Initial release.
* Added `assemble_ai_package()` to build and stage AI-ready data bundles for
  submission to ChatGPT and Claude.
* Added `submit_to_chatgpt()` to upload a data bundle to the OpenAI Responses
  API (code interpreter) and retrieve a DOCX interpretive report.
* Added `submit_to_claude()` to upload a data bundle to the Anthropic API
  (Files API with code execution) and retrieve a DOCX interpretive report.
* Added `submit_to_claude_diag()` to diagnose failed `submit_to_claude()`
  responses from a saved debug snapshot.
* Added `render_ai_docx()` to convert AI-generated DOCX reports to PDF via
  LibreOffice in headless mode.
