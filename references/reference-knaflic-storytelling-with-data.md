# Storytelling with Data: A Data Visualization Guide for Business Professionals — Cole Nussbaumer Knaflic
**Format**: English text and illustrated PDF | **Pages**: 284 PDF pages | **Sections**: 10 chapters | **Depth**: study
**Edition**: John Wiley & Sons, 2015. The printed page numbers below correspond to PDF pages 16 positions later.

## Mental Model (read first)
A search for a finding and an explanation of that finding ask different things of a graph. Explore widely enough to learn something. Then decide who needs to know it, what they can do about it and how the evidence will help. The work of turning a set of numbers into an intelligible comparison belongs to the person communicating it.

## Frameworks & Structure
### 1. The importance of context
*Chapter 1, pp. 19–33.*

**Exploration and explanation.** Trying a hundred views may uncover two things worth communicating. Asking an audience to work through all hundred again spends its attention on the search. On the other hand, removing a finding simply because it weakens the case creates a misleading story. The opposing evidence and context required vary with the situation and how well the audience knows and trusts the presenter.

**Who, what and how.** Narrow the audience to the people who can act. What have they already heard? What might make them receptive or resistant? How well do they know the work and the person presenting it? Establish what they should know or do, the tone and the way the message will reach them. Then ask which available data can support it. A requester may be carrying essential background in their head. Draw it out before opening the graphing tool.

Consider a teacher confronting incoming fourth graders’ reluctance toward science. A summer pilot exposed younger children to the subject and surveyed their attitudes before and after. Parents, future participants and other teachers have different questions. Continued funding puts the budget committee at the center. The point of the comparison for that group is an explicit request for approval to continue.

**Communication medium, figure 1.1.** In a room the presenter controls pace, observes reactions and can supply details when asked. In an email or document, readers control the order and may have no chance to ask. Move the needed explanation into the artifact as the speaker’s control diminishes.

**Three-minute story.** Set the slides aside. Give the explanation, evidence and request aloud in three minutes. This prepares the presenter to respond when a half-hour slot shrinks. Condense further to the **Big Idea**, a complete sentence with a distinct point of view and what is at stake (Nancy Duarte, *Resonate*).

**Storyboard.** Put one intended point on each movable note. Rearrange or discard points until they lead to the decision. Discuss the outline with a collaborator while a change in direction costs little.

### 2. Choosing an effective visual
*Chapter 2, pp. 35–69.*

| Task | Useful form | Conditions and common failure |
|---|---|---|
| Communicate one or two values | **Simple text** | Keep the baseline, unit and comparison that give the numbers meaning. A single percent change can conceal the original magnitudes. |
| Find exact values or different units | **Table** | Organize rows and columns for lookup. Readers with different interests can find their own rows. |
| Scan magnitude patterns in a table | **Heatmap** | Strength of shading can guide a scan while the table preserves values. |
| Examine two quantitative variables | **Scatterplot** | A reference line can make a meaningful threshold easier to spot. |
| Show change over continuous time | **Line graph** | Equal distances must represent equal intervals. To explain a long wait, show its range as well as its average. |
| Compare change between two states | **Slopegraph** | Keep endpoint labels legible and identify what the two states mean. It does not show the path between them. |
| Compare category magnitudes | **Bar chart** | Use a zero baseline because length carries quantity. Horizontal bars often accommodate long labels better. |
| Show contributions to a whole | **Stacked bars** | Compare the segments on a common baseline. In a 100% horizontal stack, both ends can supply a baseline. |
| Explain additions and subtractions to a total | **Waterfall** | In figure 2.17, 100 people + 30 hires + 8 transfers in − 12 transfers out − 10 exits = 116. |
| Fit very different magnitudes together | **Square areas** | In figure 2.20, 100 screens, 25 on-site interviews and 9 offers fit in 10 × 10, 5 × 5 and 3 × 3 squares. Avoid asking for close area judgments. |

**A table competes with a voice.** It is valuable when people need to read different rows. During a talk, reading across columns can cost the presenter the audience’s ears. Pull out the comparison that matters now. If that loses too much, point to the full table in an appendix.

**Scale and labels.** In the historical tax example, starting at 34 makes bars for 35% and 39.6% measure 1 and 5.6. The heights imply a 460% increase. Measured from zero the increase is about 13%, a change of 4.6 percentage points. Preserve the zero baseline for bars. A line uses relative position and may start higher. Make the range evident and guard against enlarging trivial fluctuations. A quiet axis supports reading a trend. Direct numbers help when specific values matter. In figure 2.13 keeping both makes the correction to the baseline visible.

**Direction and order.** In a group of bars, spacing tells readers what to compare first. Keep a natural category order when one exists. Otherwise rank according to the question. Making long labels horizontal can save the reader a page of tilted text.

**Parts of a whole.** In the tilted supplier pie, the 31% slice for B can look larger than A at 34%. Flattening removes the distortion of perspective and still leaves a difficult angle judgment. Donuts ask for comparisons along arcs. A common baseline makes the rank easier to see. The sorted bars in figure 2.23 explicitly carry the 100% total to recover some of the lost sense of a whole. A deliberate reason for a pie deserves consideration. Habit is a poor one.

**Two vertical axes.** Which series belongs to which scale? Try labeling the second series directly or using two vertically aligned graphs with a shared horizontal axis and individual scales on the left. Matching colors to axes spends a cue that might serve the explanation better. Even an easy-to-read juxtaposition may suggest a relationship the data do not establish.

### 3. Clutter is your enemy!
*Chapter 3, pp. 71–98, especially figures 3.5–3.12 and the six edits on pp. 92–97.*

Clutter occupies space without improving understanding. The mere appearance of difficulty can deter a reader. Spend effort on making the structure visible.
- **Proximity** groups nearby marks. Spacing can change whether the eye reads across rows or down columns.
- **Similarity** associates matching colors, shapes or styles. Give the same encoding the same meaning across a display and across slides.
- **Enclosure** marks groups, even with light shading. It can distinguish forecast from actual data without heavy boxes.
- **Closure** allows a chart to remain a recognizable whole after unnecessary borders or background fills are removed.
- **Continuity** lets aligned bar ends remain legible across consistent white space after the axis line is removed.
- **Connection** can overpower similarity of shape or color. A line may pair two items before their individual features register. Enclosure is usually stronger still, depending on the line’s weight and darkness.
In the ticket-volume graphic, remove the outer border, reconsider gridlines, remove needless markers, simplify axis labels, move series names beside their lines and match each name to the line color. The last two steps combine proximity and similarity to eliminate repeated trips to the legend. A thin gray grid can stay if readers need to trace a value back to the axis.
Keep dollar signs, percent signs and separators in large numbers. A reader inspecting a cell should not have to return to a title to remember what the number means.

### 4. Focus your audience's attention
*Chapter 4, pp. 99–126.*

Scan a field of digits for the six 3s. Alter their intensity and the deliberate search becomes almost immediate. Such **preattentive attributes** can direct the first glance and establish an order for what comes next. Position and length can carry quantity. Different hues discriminate categories but supply little natural order.

**What is being made harder to see?** During exploration, postpone most strong highlighting. In explanation, pick a point worth seeing first. In the ticket example, let both series outweigh axes and labels, then make the line for processed tickets darker. The fact that work completed falls below work received becomes easier to see. Labeling every observation would set up another competition.

**Color has a history within a presentation.** If four colors identify regions, keep those associations. If a single accent consistently means to look here, the audience learns that convention too. A change can signal a genuine shift in tone or topic. Changing charts and palettes for entertainment makes readers relearn the design.

Consider whether a viewer with difficulty distinguishing reds and greens can still pick out the point. Inspect the result under a color-vision simulation. Try emphasizing one side of a comparison at a time. A pale green from a brand palette may lack contrast on white. Bold black on gray can serve the attention task better.

### 5. Think like a designer
*Chapter 5, pp. 127–150.*

**Affordances** guide the reader’s use of a visual. Choose the form for the task, highlight the important material, eliminate distractions and establish hierarchy. A suggestion of at most 10% highlighting comes from Lidwell, Holden and Butler’s *Universal Principles of Design*. Its force lies in the dilution of emphasis as more of the field receives it.

In the newly married adults example, a shared axis and four lines replace 25 separate bars. The aggregate series adds little for this particular comparison. That is the reason to remove it here. In other cases the total may be the very context a reader needs. For a long demographic table, super-categories such as age, education and income can give the reader an entry point.

**Accessibility and aesthetics.** Use straightforward words, define abbreviations, keep type legible and align titles and labels where readers need them. An annotation can put an event or a caveat beside the relevant value. Intentional spacing, alignment and restraint can make the work look approachable.

Ask someone where their eyes went first. In the vehicle scatterplot one reader started with the labels and another went straight to the red quadrant. A designer’s own path through the evidence is only one possibility.

**Acceptance.** Explain the advantage of a change and show alternatives. Ask an influential participant privately for feedback and act on it. If an established display is hard to displace, ask someone with no stake in either version to talk through what they see. Resistance can expose a flaw in the replacement.

### 6. Dissecting model visuals
*Chapter 6, pp. 151–162. Figures 6.1–6.5.*

1. **Campaign progress.** Data extend through day ten of a thirty-day month. Line weight, color and a labeled endpoint give current progress priority. The $50,000 goal and last year’s curve remain quiet reference points. Five-day labels suit this view. Week labels would be another way to organize the period.
2. **Sales forecast.** A solid line through 2014 gives way to a thinner dotted line. Words and light shading beneath the axis reinforce the change in status. Dates in the annotations connect to selected markers. Growth of 10% a year from 2015 is an assumption in the illustration. The footnote marks a place to explain its basis.
3. **Goal attainment.** Miss, meet and exceed form a scale. Put missed goals on the shared lower baseline. Red and selective numbers draw attention to the climb to 42% in the third quarter of 2015. The equal heights of the 100% columns conceal growth in the project base. A note restores that context.
4. **Director population.** Separate attrition below zero from the remaining directors and additions through promotions and acquisitions above it. At the top the labeled gap grows from 28 to 112 in the scenario. It depends on the forecast assumptions. The figure reserves a place for methodology.
5. **Development priorities.** Rank the rows by the total share naming a priority among their first three choices. Within each row, order the segments from first to third choice and lighten the tint across those ranks. The top three rows stand out. Subdued labels keep exact shares available. Row order and segment order answer different questions.

### 7. Lessons in storytelling
*Chapter 7, pp. 165–184.*

Begin with the setting, the audience as the party that can act, the imbalance, the desired balance and a way to bring it about (Cliff Atkinson, *Beyond Bullet Points*). Develop the difficulty and the evidence in terms of what motivates this audience. End with what they can do.

**Sequence.** Walk through the inquiry chronologically when the process is important to establishing trust. With a trusted adviser and a decision maker interested first in the consequence, open with the call to action, then supply the reasons. Set expectations about the audience’s role and when to ask questions. A spoken explanation can adapt. A written one must anticipate more of its readers’ needs.

**Test the finished communication.** Write the headlines first and read them in sequence for horizontal logic. Check vertically that each page supports its headline. Now reverse the storyboard. Leaf through the finished work and write the main point actually conveyed by each page. Compare that list with the intended outline. A gap can call for an addition, a cut or a move. A fresh reader can expose the gap more quickly.

**Repetition.** Preview the main points, develop them, then recap what the audience should know and do. Each pass gives the next one a job.

### 8. Pulling it all together
*Chapter 8, pp. 187–204.*

Understand the context, choose a display, remove clutter, guide attention, design for the reader and tell the story. Changing the display can reveal that the initial headline needs revision. A sequence around one graphic can also be a smaller story within a larger presentation.

### 9. Five practical choices
*Chapter 9, pp. 207–240.*

**Dark background.** White is the usual preference. Where a client’s established style calls for black, re-evaluate contrast from that starting point. Gray can recede, white can lead and yellow that vanished against white can become striking. Even with identical survey data, the change alters tone.

**Live build and circulated version.** For *Moonville*, orient listeners to the empty frame before revealing successive stretches of the active-user curve. Explain the periods of growth and plateau. Keep the definition of active users, unique users in the past thirty days. The annotated final view distinguishes 94,255 users in May from the expectation of passing 100,000 in June. If the stages share a slide, the annotated view must be what prints. With separate slides, circulate that final view on its own.

**Ordering feature satisfaction.** Sorting on the two highest ratings, giving black to nonuse and talking about dissatisfaction sends three different signals. For one point, make order, color and words agree. To discuss all three, let the audience learn one base order and change the emphasis without shuffling the features each time. A written version can put the three explanations beside the evidence.

**Tangled lines.** For a live explanation, emphasize one series against its peers in turn. To separate the series, stack plots to share the years or place them side by side to compare heights against the same vertical scale. When full context matters, repeat all lines in each panel and highlight a different one each time. Keep both axis minima and maxima fixed. This denser option often suits a report.

**Alternatives to two pies.** The summer pilot’s positive responses rose from 44% to 68% among the hundred students surveyed. Two numbers suffice for that message. Paired bars show changes by response. A 100% stack keeps the whole visible and allows reading from either end of the scale. A slopegraph makes changing values easy to follow but can reverse the order of adjacent response categories. Preserve ordinal order with bars when it matters.

### 10. Practice and team capability

*Chapter 10, pp. 241–255.*

Learn the tools well enough to implement a choice, sketch alternatives on paper and reserve time for iteration and feedback. Collect effective examples, examine how they work and develop a style suited to the task. Gray, blue and Arial are preferences in these examples.

A team can develop a shared vocabulary by critiquing work in progress, trying a regular makeover or running a workshop around its own examples. Give interested colleagues time to become internal advisers. Where a particular recurring presentation exceeds available time or skill, external help can establish a story that the team adapts for later venues. These approaches can work together.

## Worked Example
**Pricing a new product, figures 8.1–8.19, especially pp. 189, 192, 195–197, 199–204.** The VP of Product needs a recommended range. Competitor prices over time are one input. The first headline suggests every product has declined in price since C launched in 2010.

Individual line graphs clarify each history but make a comparison within a year difficult. Overlay the lines on a common time axis. Remove competing marks, label the lines, give both axes titles and align the title and interpretation cues with the data. Now test the claim by directing attention to different parts of the same field.

A and B were priced similarly, B slightly lower. Their prices declined after C arrived. New entrants C, D and E undercut existing prices at launch, yet their prices rose between their respective launches and the end of the comparison. The distinction between incumbents and entrants changes the headline.

In the five-minute presentation, use that tension to introduce convergence. In 2014 prices ran from $180 for C to $260 for A, with a reported average of $223. The final view marks that average and a separate proposed band of $150–$200. The recommendation aims to enter below the average. The band is a competitive proposal in this scenario, distinct from the observed range.

## Decision Rules & Judgment
- If the audience or action is vague, resolve that before choosing the chart.
- If the task is exact lookup, mixed units or simultaneous comparison, consider a table despite the book's caution about tables during speech.
- If length encodes a bar value, preserve zero. If a line axis starts above zero, make the range clear.
- If a reader needs a numerical qualifier to interpret the claim, it is not clutter.
- If the audience is exploring, do not force a single highlighted interpretation.
- If emphasis obscures opposing evidence, restore an inspectable neutral context.
- If credibility turns on the method, walk through it. If the decision takes priority, lead with the request and substantiate it.
- If the artifact must travel without its presenter, add the written narrative it needs.

## Key Takeaways
1. Context precedes visualization.
2. Choose the chart for the reader's task.
3. Remove decoding effort while preserving evidence.
4. An accent can make competing patterns harder to see.
5. Titles, charts and narrative must agree about what is established.
