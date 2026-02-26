# Presentation Toolkit

A structured system for AI-assisted presentation creation. Feed it client data and meeting transcripts, get slide content with storytelling built in.

Designed for use with Claude Code, Codex, or any LLM that can follow structured instructions.

## How It Works

```
INPUT                    PROCESS                     OUTPUT
-------------------      ----------------------      -------------------
Client brief        -->  1. Extract key insights -->  Slide deck content
Meeting transcript  -->  2. Select narrative arc -->  Speaker notes
Audience context    -->  3. Apply hooks/patterns -->  Sticky note cues
                         4. Build emotional arc
                         5. Generate slide content
```

---

## 1. INPUT SCHEMA

### Client Brief Template

```yaml
client:
  company: ""
  industry: ""
  size: ""  # startup / SMB / enterprise
  challenge: ""  # what problem are they solving
  product_or_service: ""

audience:
  who: ""  # roles, titles
  level: ""  # novice / familiar / expert / mixed
  current_belief: ""  # what they think now
  target_belief: ""  # what they should think after
  one_action: ""  # the single CTA

presentation:
  duration_minutes: 20
  context: ""  # keynote / workshop / sales pitch / internal
  language: ""  # en / pl
```

### Meeting Transcript Format

```
[SPEAKER]: statement
[SPEAKER]: statement
...
```

Or raw text - the system extracts:
- Key decisions made
- Pain points mentioned
- Numbers/metrics shared
- Quotes worth using
- Objections raised

---

## 2. NARRATIVE STRUCTURES

### Structure A: The 9-Act Arc (default for business)

| Act | Slides | Purpose | Emotion Target |
|-----|--------|---------|----------------|
| 1. HOOK | 1-2 | Break expectations | Curiosity |
| 2. THREE MOMENTS | 3 | Establish credibility | Recognition |
| 3. PROOF STORIES | 3-5 | Show evidence | Trust |
| 4. THE PROBLEM | 2-3 | Show why status quo fails | Frustration |
| 5. THE SOLUTION | 2-3 | Your approach | Relief |
| 6. WHY NOW | 1-2 | Market timing | Urgency |
| 7. BUSINESS MODEL | 1-2 | How it works financially | Confidence |
| 8. DIFFERENTIATOR | 2-3 | What makes this unique | Empowerment |
| 9. THE CLOSE | 1-2 | Clear CTA | Action |

**Best for:** Investor pitches, sales presentations, keynotes.

### Structure B: Hero's Journey (for transformation stories)

| Stage | Slide Purpose | Example Line |
|-------|---------------|-------------|
| Ordinary World | Status quo | "Most companies do X..." |
| Call to Adventure | The question | "What if X is wrong?" |
| Refusal | Why change is hard | "I resisted too..." |
| Meeting Mentor | Credibility | "Then I learned from Y..." |
| Crossing Threshold | Decision point | "We decided to try..." |
| Tests & Allies | Struggle + proof | Case studies, failures |
| Ordeal | Breakthrough | "Everything changed when..." |
| Reward | The insight | Your framework/solution |
| Return | Application | CTA with clear steps |

**Best for:** Thought leadership, workshops, personal brand talks.

### Structure C: Problem-Solution Sprint (for short pitches)

| Phase | Slides | Content |
|-------|--------|---------|
| PAIN | 2 | Ultra-specific problem + amplification |
| PROOF | 2 | Evidence the problem is real + costly |
| PATH | 2 | Your solution + how it works |
| PAYOFF | 1 | Results + CTA |

**Best for:** 5-10 minute pitches, demo intros, elevator decks.

---

## 3. HOOK PATTERNS

The first 60 seconds determine everything. Pick one.

### Hook 1: Curiosity Gap
```
Opening: Provocative claim that contradicts expectations
Middle: Systematic proof/disproof
Close: Revelation that reframes everything
```
**Example:** "The best pitch decks have zero bullet points."
**Use when:** Audience thinks they know the topic.

### Hook 2: Vulnerability to Trust
```
Opening: Personal failure (specific, not generic)
Middle: What you learned
Close: Universal principle they can apply
```
**Example:** "I lost $50K on my first startup because I ignored one signal..."
**Use when:** You need deep trust fast.

### Hook 3: Myth Deconstruction
```
Opening: "Everyone believes X..."
Middle: "Here's why they're wrong..." (with evidence)
Close: "The reality is Y, which means..."
```
**Example:** "Everyone says 'fail fast.' That advice killed three of my projects."
**Use when:** Challenging industry dogma.

### Hook 4: The Three-Layer Story
```
Layer 1: What happened (scenario)
Layer 2: What they were thinking (processing)
Layer 3: What applies universally (principle)
```
**Use when:** Teaching through case studies.

### Hook 5: Problem Amplification
```
1. The problem (ultra specific, 2-3 sentences)
2. How it affects YOU (personal connection)
3. Why everyone misses it (authority position)
4. What actually works (solution)
```
**Use when:** Selling a solution to a known pain.

### Hook 6: The Counterintuitive Number
```
Opening: A surprising statistic that breaks mental models
Bridge: "Let me explain why this matters to you..."
```
**Example:** "93% of strategies fail. Not because they're bad - because they're never executed."
**Use when:** Data-driven audiences, B2B.

### Hook 7: The Shared Enemy
```
Opening: Name a frustration the audience knows intimately
Escalate: Show how it's worse than they think
Pivot: "There's a way out..."
```
**Example:** "Raise your hand if you've sat through a meeting that should've been an email."
**Use when:** Building rapport with a frustrated audience.

### Hook 8: The Time Machine
```
Opening: "3 years ago, I was sitting where you are..."
Journey: What changed and why
Landing: "Here's what I wish someone had told me then"
```
**Use when:** Mentorship positioning, experience gap.

---

## 4. VIRAL PATTERNS FOR SLIDES

Extracted from 127 tested viral content patterns. Adapted for presentation slides.

### Pattern: Mirror Effect (from wzorzec-1)
**Psychology:** People engage when they see themselves.
**Slide technique:** Tell a relatable micro-story. End with "Sound familiar?"
**Use in:** Opening slides, problem identification.

### Pattern: Vulnerability Loop (from wzorzec-2)
**Psychology:** Admitting weakness builds immediate trust.
**Slide technique:** Share a specific failure with date, numbers, consequences. Then the lesson.
**Use in:** Credibility slides, personal story moments.

### Pattern: Cognitive Dissonance (from wzorzec-3)
**Psychology:** Challenge a belief they hold. Force them to resolve the conflict.
**Slide technique:** Bold claim slide -> Evidence slide -> New framework slide.
**Use in:** Hook, problem section, differentiation.

### Pattern: Shared Struggle (from wzorzec-4)
**Psychology:** "We're all in this together" creates instant community.
**Slide technique:** Name a universal frustration with specific details.
**Use in:** Opening, rapport building, problem section.

### Pattern: Instant Inspiration (from wzorzec-5)
**Psychology:** Show a single brilliant example. Let it speak.
**Slide technique:** One image. One sentence. Let silence do the work.
**Use in:** Pattern interrupts, energy resets mid-presentation.

### Pattern: Authority Transfer (from wzorzec-7)
**Psychology:** Reference external authority to amplify your point.
**Slide technique:** Quote + source + your interpretation.
**Use in:** Proof stories, framework introduction.

### Pattern: Surprising Facts Cascade (from wzorzec-9)
**Psychology:** Series of unexpected facts leading to one conclusion.
**Slide technique:** Stat -> Stat -> Stat -> "So what does this mean?"
**Use in:** Why Now section, problem amplification.

### Pattern: Provocative Thesis (from wzorzec-14)
**Psychology:** Bold statement forces engagement - agree or disagree.
**Slide technique:** One sentence on a blank slide. Pause. Then defend it.
**Use in:** Hook, section transitions, closing.

### Pattern: The Pratfall Effect (from wzorzec-32)
**Psychology:** Competent people who show imperfection become more likeable.
**Slide technique:** "Here's what I got wrong..." followed by what it taught you.
**Use in:** Credibility building, trust moments.

### Pattern: Common Enemy (from wzorzec-33)
**Psychology:** People unite against shared adversaries.
**Slide technique:** Name the broken system/process. Show your alternative.
**Use in:** Problem section, differentiation.

---

## 5. EMOTIONAL ARCHITECTURE

Every great presentation is an emotional journey, not an information dump.

```
Curiosity -> Recognition -> Frustration -> Hope -> Empowerment -> Action
```

| Slide Position | Target Emotion | Technique |
|----------------|----------------|-----------|
| Opening | **Curiosity** | Counterintuitive claim or question |
| After Hook | **Recognition** | "This is you, right?" moment |
| Story Moments | **Validation** | "You're not crazy for feeling this" |
| Problem Section | **Frustration** | Amplify the pain they already know |
| Solution Reveal | **Relief** | Show visible progress, hope |
| Proof Stories | **Empowerment** | "Here's the hidden truth" |
| Business Model | **Trust** | Transparency, clear numbers |
| Close | **Belonging** | "People like us do X" |

### Energy Management

```
HIGH  |    *         *              *
      |   / \       / \            / \
      |  /   \     /   \          /   \
      | /     \   /     \        /     \
LOW   |/       \_/       \______/       \
      |
      +-------------------------------------->
       Hook  Story  Problem  Solution  Close
```

Never stay at one energy level. Alternate tension and release.

---

## 6. SLIDE CONTENT RULES

### Hard Constraints
- **Max 6 bullets per slide.** More = split.
- **Max 12 words per bullet.** Trim ruthlessly.
- **One idea per slide.** If you see "and", split it.
- **8-25 slides total.** For a 20-min talk, aim for 15-18.
- **Numbers beat adjectives.** "$200K saved" not "significant savings."

### Storytelling Rules
- **Start with tension.** Hook must create cognitive dissonance.
- **Three beats.** Every story: setup, conflict, resolution.
- **Concrete details.** "2015" not "a few years ago."
- **End with insight.** Every story teaches something.
- **Specificity > Generality.** One vivid example beats ten generalizations.

### Anti-Patterns (kills engagement)
- Generic problem statements
- Solution without showing the problem first
- Corporate tone ("we", "one") - use "I" and "you"
- Single format throughout - mix story + data + humor
- No vulnerability - audiences connect to humans, not experts
- Expected structure - break pattern, then explain

---

## 7. SLIDE TEMPLATES

### Title Slide
```
[TITLE]
[SUBTITLE]

"[TAGLINE - one provocative line]"
```

### Story Box Slide
```
## Moment [N]: [TITLE]

> [YEAR]: [CONTEXT - what happened]
> [TENSION - the struggle]
> -> [INSIGHT - what it taught]
```

### Comparison Slide
```
## [TITLE]

| Before / Old Way          | After / New Way           |
|---------------------------|---------------------------|
| [Point 1]                 | [Point 1]                 |
| [Point 2]                 | [Point 2]                 |
| [Point 3]                 | [Point 3]                 |
```

### Stats Grid Slide
```
## [TITLE]

[BIG NUMBER 1]     [BIG NUMBER 2]     [BIG NUMBER 3]
[label]             [label]             [label]
```

### Quote Slide
```
"[QUOTE LINE 1]
 [QUOTE LINE 2]"

- [ATTRIBUTION]
```

### CTA Close Slide
```
## [HEADLINE]

[What to do next - specific action]
[Contact / URL / next step]
```

---

## 8. SPEAKER NOTES FORMAT

For each slide, generate:

```
## Slide [N]: [TITLE]

ICONS: [1-2 delivery cues]
KEYWORDS: [2-4 words to glance at]
ACTION: [what YOU do physically]

SPEAK:
"[Verbatim text to say]

[PAUSE]

[Next line]"

TRANSITION: "[Bridge to next slide]"
```

### Delivery Cue Icons
| Icon | Meaning |
|------|---------|
| MIC | Voice emphasis - deliver with power |
| WATER | Drink water - natural pause |
| JOKE | Humor moment |
| DEMO | Switch to live demo |
| ASK | Question to audience |
| PAUSE | Let the point land |
| POINT | Direct attention to screen |
| WALK | Change position on stage |
| DATA | Emphasize the numbers |
| KEY | The ONE thing they must remember |
| ENERGY | Increase pace |
| QUIET | Lower voice, draw them in |

---

## 9. PROMPT CHAIN

Use this sequence when generating a presentation:

### Step 1: Extract (from transcript/brief)
```
From the following [transcript/brief], extract:
1. Top 3 pain points mentioned
2. Key metrics/numbers shared
3. Decisions made or proposed
4. Direct quotes worth using
5. Objections or concerns raised
6. The core transformation (before -> after)
```

### Step 2: Structure
```
Given these insights and the audience context:
- Select narrative structure (9-Act / Hero's Journey / Sprint)
- Choose 2-3 hook patterns that fit
- Map the emotional arc
- Assign insights to slide positions
```

### Step 3: Draft Content
```
For each slide, generate:
- Title (max 8 words)
- Content (following slide template)
- Speaker note (verbatim text)
- Delivery cue (icon + action)
- Transition to next slide
```

### Step 4: Sharpen
```
Review the draft against:
- [ ] Every claim has evidence or source
- [ ] Emotional arc has peaks and valleys
- [ ] No slide has more than 6 bullets or one idea
- [ ] Hook creates genuine cognitive dissonance
- [ ] CTA is specific and actionable
- [ ] Stories have concrete details (dates, numbers, names)
```

---

## 10. QUICK REFERENCE

### Which Structure?
| Presentation Type | Structure | Key Hook Pattern |
|-------------------|-----------|------------------|
| Investor pitch | 9-Act Arc | Problem Amplification |
| Thought leadership | Hero's Journey | Myth Deconstruction |
| Technical demo | Sprint | Curiosity Gap |
| Sales presentation | 9-Act Arc | Shared Enemy |
| Workshop intro | Hero's Journey | Vulnerability to Trust |
| Internal strategy | Sprint | Counterintuitive Number |

### Which Hook?
| Audience State | Best Hook |
|----------------|-----------|
| Think they know everything | Myth Deconstruction |
| Skeptical of you | Vulnerability to Trust |
| Bored / low energy | Curiosity Gap |
| Frustrated with status quo | Shared Enemy |
| Data-driven | Counterintuitive Number |
| Don't know you at all | Three-Layer Story |

---

## License

MIT. Use it, fork it, build on it.

## Credits

Storytelling patterns extracted and adapted from piszemywirale.pl (127 viral content patterns).
Presentation framework by Maciej Jankowski (structureclarityconfidence.com).
