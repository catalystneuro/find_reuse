# Confirming reuse

Everything the manual check of the classifier's REUSE calls takes and produces.
Candidates go in at the top, one reviewer's work sits in the directory named
after them, and confirmed reuse comes out. See [how_to_review.md](../how_to_review.md)
for how the steps fit together.

```
reuse_confirmation/
  reviewers.json                              who reviews
  reuse_candidates.json                       every pair still to be checked
  pauladkisson/
    pauladkisson-assignment-indirect.json     what they still have to read
    pauladkisson-assignment-direct.json
    pauladkisson-reviews.json                 what they decided
  all_reviews.json                            what everybody decided
  confirmed_reuse.json                        what came out reuse
```

The top of the tree is what everybody shares; a directory below it is one
person's.

Every filename repeats the username its directory already carries. These files
get sent to people one at a time, and two of them side by side in a chat window
should not be distinguishable only by which folder they came out of. The
redundancy is the point: which directory a file sits in stops mattering.

## `reviewers.json`

Who reviews. Two names, because they do two different jobs.

```json
[{"username": "rly", "name": "Ryan Ly"}]
```

`username` names the directory below and every file in it, so it has to be
stable and usable as a filename — a GitHub handle already is, which is why it is
the obvious thing to use. Changing someone's username means renaming their
directory and its files to match; nothing does that for you.

`name` is who that is, for whoever opens this file to decide who should take a
round. Nothing reads it. That is fine here in a way it would not be in a
generated file: this one is kept by hand and meant to be read by a person.

Assigning to a username that is not listed is refused rather than obeyed — a
typo would otherwise deal pairs to somebody who does not exist, taking them out
of circulation and giving them to nobody. So is a username that could not name a
file, since one quietly rewritten into a usable form would come back as somebody
else, holding none of their own work.

## `reuse_candidates.json`

Every (paper, dandiset) pair the classifier called REUSE, with everything needed
to judge it: the paper, the dataset, the paper it cited, the model's reasoning
and the passages it quoted. Alongside those, the fields a round is cut on,
including `dandi_reason` — why this pair counts as DANDI data, which is a
different question from whether DANDI hosts the modality it reused — and
`cited_source`, how the dataset came to name the paper the pair was built from.
Most of them name none and a model was asked to pick one, so that field is the
difference between a pairing DANDI asserts and one nothing stands behind.
`shared_paper` names the other dandisets naming that same paper, each with its
own relation: a paper covering four datasets is cited once, and what the citing
work then says about the data is not attributable to any one of them. Written
by `src.review.build_candidates`, sorted by pair, so rerunning the pipeline
shows up as the pairs it added.

A paper carries two DOIs. `doi` is the work, with any version suffix collapsed
off, so a preprint issued three times counts once and is reviewed once, and it
is the key a review is filed under. `fetched_doi` is the version the text came
from, which is what the paper cache, the publisher and doi.org answer to, and so
it is what the card links to and reads the text by. For most papers the two are
the same string; where a pair merges several versions, `fetched_doi` is the one
holding the most text.

Its header says which run of the pipeline produced it — the model, the prompt
version, and the labels that run reached, per input:

```json
{"path": "output/fulltext_classifications.json",
 "models": ["openai/gpt-5.6-luna"], "prompt_versions": [5],
 "labels": ["MENTION", "NEITHER", "REUSE"]}
```

That is the version of a candidate list. Two of them are comparable only if this
matches, and it is what identifies the run a set of reviews was checking.

## `<username>/<username>-assignment-<pathway>.json`

Which pairs are whose, nested paper to dataset the way the reviews are. Pairs
only — the records are in the candidate list, and storing them twice would only
let the two disagree.

```json
{"reviewer": "rly", "pathway": "indirect",
 "pairs": {"10.1002/acn3.70285": ["000768"]}}
```

A queue, not a history: only what that person still has to read. Reviewing a
pair takes it out, so these files stay short and a finished round leaves an
empty one. What a round did not get through carries into the next.

Every dataset one paper reused is in one person's queues, so nobody reviews half
a paper. One file per pathway, but a session opens both of a reviewer's together,
because a dandiset's pairs are split between them and no one queue holds a
dataset whole.

Regenerable in principle, but not in practice: who was asked to read what is a
decision, and dealing again from scratch would not necessarily reach the same
one. Written by `src.review.assign_reviews`.

## `<username>/<username>-reviews.json`

One person's reviews, written by the dashboard as they work, nested paper to
dataset to what was decided about that pair.

```json
{
  "reviewer": "rly",
  "reviews": {
    "10.1002/acn3.70285": {
      "000768": {"call": "reuse"},
      "000026": {"call": "mention", "note": "Cited for the method."}
    }
  }
}
```

A review is one person's read of one pair: a `call`, and a `note` saying why
where the call is not obvious. A paper reusing four datasets stands in four
separate relationships, so it holds four reviews under its DOI. Both queues write
to this one file, since a pair belongs to one of them only, and one session
covers both, so nothing races to overwrite it. This is the file that accumulates
across rounds, and a session reads it alongside the assignment so that past calls
stay on screen under **Reviewed** — or under the call they were given, which is
how a second pass finds every pair it left **Unsure**.

**This is the one file here that cannot be regenerated.** The classifications it
checks can be re-run at any time; a person's reading of a paper cannot. It
carries nothing about the model or the prompt that produced the classification,
so it stays valid across re-classification.

Reviewers judge independently, so two people covering the same round leave two
files; they are compared afterwards, not merged as the work is done.

### `added`

The pairs the reviewer put on the list themselves, nested the same way, and
present only once somebody has added one.

```json
{
  "reviewer": "rly",
  "reviews": {"10.1002/acn3.70285": {"000128": {"call": "reuse"}}},
  "added": {
    "10.1002/acn3.70285": {
      "000128": {"dandiset_name": "MC_Maze: macaque primary motor and dorsal premotor cortex spiking activity during delayed reaching"}
    }
  }
}
```

A paper naming a dandiset the pipeline never reached is something only a person
reading the paper can see. The dashboard's **+ Add Reused Dandiset** takes
an identifier, asks DANDI what the dataset is called, and puts the pair on the
list. Those pairs come down the `added` pathway and carry only the `reuse` call.
Removing the pair is how it is taken back. The box exists to catch reuse the
pipeline missed. The mentions and deposits a paper also names are not tracked.

An added pair therefore appears twice in this file: once under `added`, which is
what the dashboard rebuilds the row from, and once under `reviews`, which is
where its call lives alongside everybody else's.

`dandiset_name` is carried here because nothing else in the tree holds it for
these: the candidate list names the datasets the pipeline reached, and a dataset
it never reached is not in it. The name is what a call is checked against, so
six digits on their own would not be enough to review from.

`src.review.merge_reviews` reads this key to carry these pairs into
`all_reviews.json` and `confirmed_reuse.json`, where they are marked
`"source": "reviewer"`.

## `all_reviews.json`

Every pair anybody has judged, with the record it was judged on and what each
reviewer called it. The per-person files above, merged and keyed on the pair
rather than on who did the reading.

```json
{"doi": "10.1002/acn3.70285", "dandiset": "000768", "...": "...",
 "source": "classifier",
 "call": "reuse",
 "calls": {"pauladkisson": "reuse", "rly": "mention"},
 "notes": {"rly": "Cited for the method, never opened the data."}}
```

`call` is what the reviewers agreed the pair is, or null where they did not.
Rejections are in here as much as confirmations: how often the classifier was
wrong is a result too, and the two together are the only way to say either.

`source` says where the pair came from. `classifier` is a pair the pipeline
proposed; `reviewer` is one somebody added while reading the paper, and those
carry the fields only a classifier answers empty, so every record here holds
the same keys whichever it is. The `calls` header counts the classifier's own
pairs alone, since that is the number its precision is read off and a pair it
never proposed would credit it with a call it never made. `added` beside it is
how many the reviewers found.

`precision` is how often the classifier was right, per pathway, and it counts
differently from `calls`. Its unit is a paper and a dataset rather than a pair.
Some datasets are released as several dandisets that papers cannot be told
apart by, such as the MC_Maze variants, and a paper reusing one of them is
proposed for all of them. Reviewers call the one it used reuse and the rest
neither, so counted pair by pair, one correct call comes out as one
confirmation and several rejections. `config/dandiset_groups.json` lists those
groups, and a paper's pairs with the dandisets of one group are counted once,
as reuse if any of them is. A dandiset in no group is a dataset on its own.

```json
{"accepted_calls": ["reuse", "ambiguous_reuse"],
 "by_pathway": {"indirect": {"units": 577, "calls": {"...": 0},
                             "settled": 564, "accepted": 400,
                             "precision": 0.709}}}
```

`accepted_calls` are the outcomes counted as the classifier being right. They
include `ambiguous_reuse`, since in those the classifier was right that the
paper reused DANDI data and what could not be settled was which dandiset.
`settled` leaves out the units that are disputed, unanswered or unsure, which
are not evidence either way. The groups change only this count: the reviews
and the per-dandiset record in `confirmed_reuse.json` are untouched, so a paper
is still credited to the dandiset the reviewer named.

Two outcomes in that header are not calls anybody made. `disputed` is a pair
the reviewers answered differently. `unanswered` is one where every review on
it was left unfinished, which the page can produce by writing a note as it is
typed and a call only when a button is pressed. The merge names those on the
console, since a pair can otherwise be confirmed on fewer readings than it
looks to have had.

## `confirmed_reuse.json`

The pairs that came out reuse, in the same shape, which is what the rest of the
project counts. What the classifier claimed less what a person did not agree
with, and the pairs a person found that it never claimed at all.

Its header says how many reviewers had to call a pair reuse for it to be here.
One is enough by default, which is all a round dealt out disjointly can produce;
`--min-reviewers 2` is for once pairs have been read twice. A dissenting call
does not veto — what confirms a pair is how many people read it and said yes,
and the disagreement stays visible in `all_reviews.json`.

Added pairs are confirmed on the same terms. Adding one is a reviewer saying the
paper reused that dataset, so it carries their call from the moment it exists,
and one reviewer confirms it as it does anything else. `--min-reviewers 2` would
ask a second to agree, which no session yet gives them a way to do: a reviewer
sees their own finds and nobody else's.

A pair called `ambiguous_reuse` is reuse of DANDI data that names no dandiset, so
it is absent here by design: a per-dandiset count reads this file and would
otherwise credit a dataset nobody could stand behind. Counting papers means
reading `all_reviews.json` for the calls that came out `reuse` or
`ambiguous_reuse`, deduplicated by DOI — which a paper-level count off that
file already has to do, since a paper reusing three datasets is three pairs.

Both files are written by `src.review.merge_reviews`.

## `review_findings.md`

What the reviews say about where the classifier goes wrong, and the pipeline
changes that follow from it. Written by hand from the tables that
`src.review.analyze_reviews` prints, so it is as current as the last time
somebody ran that and updated it.

## All of it is committed

The reviews because they are irreplaceable, the assignments because they record
a decision, and the candidate list because it is what the assignments point into
— together they let somebody clone the repository and start reviewing. The last
two are rebuilt from the three above them whenever anybody merges again; they
are committed because they are what gets cited, not because they could not be
regenerated.
