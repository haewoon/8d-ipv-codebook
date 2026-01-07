# 8-Dimensional Interpretable Portrayal Vector (8D IPV) Codebook

A comprehensive annotation framework for analyzing how stakeholders are framed in news media.

## Overview

This codebook operationalizes stakeholder portrayal theory by synthesizing Robert Entman's functional framing approach and Theo van Leeuwen's socio-semantic inventory into 8 measurable dimensions. Each dimension is scored on a Likert scale (typically 1-5, with one binary dimension).

## Theoretical Foundation

The 8D IPV framework captures three core framing functions:
- **Salience** (Dimensions 1-2): How prominently is the stakeholder featured?
- **Attribution** (Dimensions 3-6): How is the stakeholder's agency and identity constructed?
- **Evaluation** (Dimensions 7-8): What moral judgment and legitimacy is assigned?

---

## Dimension 1: Inclusion / Salience

**Core Question:** How prominently is the stakeholder featured in the text? Are they the focus of the narrative or merely background?

| Score | Label | Definition | Indicators | Example |
|-------|-------|------------|------------|---------|
| 1 | Incidental / Background | Mentioned in passing; removal would not affect the narrative | List mention; parenthetical; minor detail | "The study (funded by Google) found..." |
| 2 | Marginal / Peripheral | Appears in a specific paragraph for supporting evidence only | Restricted to 1 paragraph; supporting role | "Local police were called, but the protest continued." |
| 3 | Substantial / Supporting | Not a protagonist but plays a meaningful supporting role | Recurring across paragraphs; involved in subplot | "OpenAI partnered with Microsoft..." |
| 4 | Prominent / Central | One of the main actors; considerable coverage devoted | Lead paragraph mention; frequent references | "Teens are facing a crisis..." (when 'Teens' is the main topic) |
| 5 | Dominant / Focal Point | The article is fundamentally about this stakeholder | Headline; high frequency; consistently the subject | "Sam Altman Returns to OpenAI" |

---

## Dimension 2: Syntactical Salience / Primacy

**Core Question:** Is the stakeholder the first-quoted source in the article?

| Score | Label | Definition | Indicators |
|-------|-------|------------|------------|
| 0 | Frame Supporter | Not the first-quoted source | Appears later in the article; quoted after other stakeholders |
| 1 | Frame Setter | First directly quoted source in the article | First-quoted source; quoted before any other stakeholder |

---

## Dimension 3: Activation / Causal Attribution

**Core Question:** Is the stakeholder a passive object, a speaking entity, or an acting agent?

| Score | Label | Definition | Indicators | Example |
|-------|-------|------------|------------|---------|
| 1 | Passive / Patient | Explicit object of others' actions; no agency | Passive voice; object position | "Teens are harmed by algorithms." |
| 2 | Circumstantial | Subject but in a static state (existence, possession) | Relational verbs (be, have); existential constructions | "Users are anxious." |
| 3 | Verbal / Mental Agency | Speaking or thinking actions; influences narrative but doesn't change physical reality | Verbal verbs (warn, say); mental verbs (think, fear) | "Experts warn about risk." |
| 4 | Behavioral / Operational | Performs routine/operational activities; mixed verbal/physical actions | Behavioral verbs (look, work, meet) | "The committee met." |
| 5 | Material / High Agency | Visible, physical action; changes states or exercises power | Material verbs (build, fire, ban, destroy, sign) | "CEO fired the team." |

---

## Dimension 4: Individualization / Humanization

**Core Question:** Is the stakeholder portrayed as a human being with a face and narrative, or as a statistical aggregate?

| Score | Label | Definition | Indicators | Example |
|-------|-------|------------|------------|---------|
| 1 | Total Assimilation | Referred to only as an anonymous mass; individual identity erased | Collective nouns; plurals without names | "The public is angry." |
| 2 | Anonymous Subgroup | A separated "some" from the whole, but still a faceless mass | Quantifiers + plurals (many, some) | "Some employees felt..." |
| 3 | Hypothetical Symbol | Generic singular used for logical explanation; not a real person | Generic singular; "any" substitution possible | "A user might feel..." (= any user) |
| 4 | Partial Individualization | Specific real individual but referred to by group identity; unnamed but has specific narrative | Specific singular noun; indefinite pronouns | "A student said..." (specific unnamed person) |
| 5 | Total Individualization | Specific individual with unique identity; subject of empathy and accountability | Proper nouns; personal pronouns (he/she) | "Sam Altman decided..." |

---

## Dimension 5: Functionalization / Identification

**Core Question:** Is the stakeholder defined by what they do (function) or who they are (identity)?

| Score | Label | Definition | Indicators | Example |
|-------|-------|------------|------------|---------|
| 1 | Relational ID | Defined by personal relationships or physical traits (most human) | Relational nouns (mother, friend) | "The mother of two..." |
| 2 | Social ID | Defined by non-occupational social attributes (age, gender, class) | Social classifiers (teen, woman) | "Teens are vaping." |
| 3 | Neutral / Mixed | Role and relational descriptions are mixed or ambiguous | Mixed description | "The teacher, a father..." |
| 4 | High Functionalization | Defined by occupation, role, or practitioner status | Role markers (worker, staff); titles (CEO) | "Employees must return." |
| 5 | Institutional Functionalization | Defined as an agent of an institution; a "function of the system" | Institutional nouns | "The FDA announced..." |

---

## Dimension 6: Scope / Representativeness

**Core Question:** Does the text treat the stakeholder as a unique individual case or as a sample representing a larger group?

| Score | Label | Definition | Indicators | Example |
|-------|-------|------------|------------|---------|
| 1 | Generic Representative | Stakeholder appears as the entire group/system itself; individuality erased | Generic plurals; universal quantifiers (all, every) | "Big Tech is destroying democracy." |
| 2 | High Genericization | Specific entity appears but functions as an example of group problems/trends | Focus on "trend" or "culture"; "Case of X shows..." | "OpenAI's error shows why the whole industry needs regulation." |
| 3 | Mixed / Bridge | Moves from specific event to general diagnosis or vice versa; responsibility is diffused | Inductive logic; mixed attribution; "Like X, others..." | "The CEO resigned, marking a shift in corporate culture." |
| 4 | High Specification | Focus on the stakeholder's specific actions and outcomes | Specific actions (signed, fired); specific timeline/details | "Altman fired the board members yesterday." |
| 5 | Unique Instance | Stakeholder portrayed as having irreplaceable unique characteristics; framed as personal/exceptional | Personal history/idiosyncrasy; "only"; "unusual/rare" | "The pilot's specific mental history caused the crash." |

---

## Dimension 7: Appraisal / Moral Evaluation

**Core Question:** What moral/emotional judgment is assigned to the stakeholder?

| Score | Label | Definition | Indicators | Example |
|-------|-------|------------|------------|---------|
| 1 | Villain / Condemned | Explicitly negative judgment; portrayed as harmful, corrupt, or morally failed | Harm/cheating language; negative sentiment; cause of problems | "Vape firms target kids." |
| 2 | Negative / Incompetent | Annoying, inefficient, or problematic; but no serious moral malice | Negative adjectives (slow, risky, weak); "The agency failed." | "The agency failed to act." |
| 3 | Neutral / Objective | No clear emotional or moral judgment; factual reporting | Neutral verbs (said, reported); balanced tone | "OpenAI released it." |
| 4 | Competent / Beneficial | Competent, problem-solving, accurately identifying risks; warning about risks shows competence | Solution verbs (solve, fix, warn); positive adjectives | "Experts warn of risk." |
| 5 | Hero / Virtuous | Explicitly positive judgment; saves others, upholds justice, shows high morality | Care/fairness language; positive sentiment | "Doctors save lives." |

---

## Dimension 8: Legitimation / Authority

**Core Question:** How is the stakeholder's right to speak or act authorized?

| Score | Label | Definition | Indicators | Example |
|-------|-------|------------|------------|---------|
| 1 | Delegitimation | Authority is explicitly doubted, challenged, refuted, or mocked | Contrast conjunctions (claimed but); doubt markers (alleged, so-called) | "The so-called expert..." |
| 2 | Low Legitimacy | Mentioned as a simple participant without authority markers | No titles; simple mention | "A user posted..." |
| 3 | Contextual Legitimacy | No explicit title or quote, but authority is implied by institutional/situational context | Institutional words (court, school) | "The committee met." |
| 4 | Deontic / Rational | Legitimacy source is external objective standards (fact, law, logic) | Modals (must, should); causal (because); reference to laws/data | "Firms must comply due to the new law." |
| 5 | High Authorization | Authority comes from a specific person via high-status title, expert status, or direct quotes | Honorifics (Dr., CEO); direct quotes; proper name + title | "Dr. Hinton stated..." |

---

## License

This codebook is released under CC-BY 4.0.
