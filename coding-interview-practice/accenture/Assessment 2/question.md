# HackerRank Assessment 2: Questions

This document rebuilds both questions from the screenshots in `Actual Image from portal HackerRank/` (primary source) cross-checked in chronological order against all 25 reference screenshots in `Markdown Images/`. It covers the problem statements, requirements, data files, and provided boilerplate only. Solutions are intentionally omitted.

> **Legend**
> - Text without a marker was read directly from the screenshots.
> - *(reconstructed)* marks content that was partly cut off, scrolled off-screen, or only implied, filled in from surrounding context.
> - ⚠️ marks an open ambiguity to settle when solving.

| # | Title | Type | Language |
| --- | --- | --- | --- |
| Q1 | Visiting Cities | Algorithmic coding (DP) | Python 3 |
| Q2 | Agent Building: Irregular-Ops Rebooking Workflow (Northbeam Airlines) | Agentic AI / multi-agent orchestration project | Python 3.12 |

The whole test had a **120-minute** time limit. The timer showed about 18–13 minutes left while Q1 was open, and about 1 hr 7 min and later 47 min left during Q2.

---

## Q1: Visiting Cities

### Problem Statement

There are a number of cities in a row, and there are two bus lines **(Red and Blue)** that go between them. Both lines visit all cities in order, but one may take longer than the other to travel between any two cities.

Starting on or moving to the Blue line takes a certain amount of extra time (`blueCost`). There is no extra time required to start on or move to the Red line.

Your task is to determine the **minimum time to travel from the first city to each of the cities**.

### Example

```text
red      = [2, 3, 4]
blue     = [3, 1, 1]
blueCost = 2
```

There are 4 cities, numbered 0 through 3. Times from city 0 to cities 1, 2, and 3 are at indices 0, 1, and 2 respectively in the `red` and `blue` arrays.

- The minimum cost to go from city 0 to itself is 0. Now `ans = [0]`.
- The time from city 0 to city 1 is:
  - `2` on the Red line
  - `3 + blueCost = 5` on the Blue line (`blueCost` applies when you start on the Blue line)
  - The minimum time to city 1 is 2 on the Red line, so `ans = [0, 2]`.
- Continuing to city 2:
  - Stay on the Red line, arriving at `2 + 3 = 5`.
  - Switch to the Blue line and arrive at `2 + 1 + 2 = 5` (`blueCost` applies when you switch to the Blue line).
  - In this case, you arrive at time 5 regardless of the carrier, so `ans = [0, 2, 5]`.
- To get to city 3:
  - Take the Red line, arriving at `5 + 4 = 9`.
  - Stay on the Blue line arriving at `5 + 1 = 6` (`blueCost` does not apply if you stay on the Blue line).
  - The minimum time is 6, so `ans = [0, 2, 5, 6]`.

The final `ans` array is `[0, 2, 5, 6]`.

### Function Description

Complete the function `minimumCost` in the editor. It has these parameters:

| Parameter | Description |
| --- | --- |
| `int red[n]` | the times to travel on the Red line |
| `int blue[n]` | the times to travel on the Blue line |
| `int blueCost` | the time penalty to start on or switch to the Blue line |

**Returns:** `long int[n+1]` *(the portal text prints `long int[n]`, while the example and all sample outputs return `n + 1` values for cities `0` through `n`)* — the minimum cost of visiting each of the cities from city 0.

### Constraints

- `2 <= n <= 2 × 10^5`
- `1 <= red[i], blue[i], blueCost <= 10^9`

> ⚠️ Sample Case 0 uses `n = 1`, which is below the stated lower bound of 2. Your solution should still handle `n = 1`.

### Input Format for Custom Testing *(reconstructed: standard HackerRank layout, confirmed by the samples and `__main__`)*

```text
n             <- size of red
red[0..n-1]   <- one value per line
n             <- size of blue
blue[0..n-1]  <- one value per line
blueCost
```

### Sample Case 0

**Sample Input For Custom Testing**

```text
STDIN   Function
-----   --------
1       red[] size n = 1
5       red = [5]
1       blue[] size n = 1
3       blue = [3]
1       blueCost = 1
```

**Sample Output**

```text
0
4
```

**Explanation**

- You are already at city-0, so the time taken to reach city-0 is 0.
- The time to reach city-1 from city-0:
  - take the Red line: `5`
  - take the Blue line: `3 + 1 = 4`
- The minimum time to reach city-1 is `4`.

### Sample Case 1

**Sample Input For Custom Testing**

```text
STDIN   Function
-----   --------
2       red[] size n = 2
40      red = [40, 20]
20
2       blue[] size n = 2
30      blue = [30, 25]
25
5       blueCost = 5
```

**Sample Output**

```text
0
35
55
```

**Explanation**

- The time to reach city 0 is always 0.
- The time to reach city 1 is:
  - Red line: `40`
  - Blue line: `30 + 5 = 35`
  - The minimum is `35`, on the Blue line.
- The time to reach city 2 is:
  - Red line: `35 + 20 = 55` (moving to Red is free)
  - Blue line: `35 + 25 = 60` (there is no penalty since you were already on the Blue line)
  - The minimum is `55`.

### Provided Boilerplate (Python 3)

```python
#!/bin/python3
# ... (standard imports collapsed: math, os, random, re, sys)

#
# Complete the 'minimumCost' function below.
#
# The function is expected to return a LONG_INTEGER_ARRAY.
# The function accepts following parameters:
#  1. INTEGER_ARRAY red
#  2. INTEGER_ARRAY blue
#  3. INTEGER blueCost
#

def minimumCost(red, blue, blueCost):
    # Write your code here

if __name__ == '__main__':
    fptr = open(os.environ['OUTPUT_PATH'], 'w')

    red_count = int(input().strip())

    red = []

    for _ in range(red_count):
        red_item = int(input().strip())
        red.append(red_item)

    blue_count = int(input().strip())

    blue = []

    for _ in range(blue_count):
        blue_item = int(input().strip())
        blue.append(blue_item)

    blueCost = int(input().strip())

    result = minimumCost(red, blue, blueCost)

    fptr.write('\n'.join(map(str, result)))
    fptr.write('\n')

    fptr.close()
```

---

## Q2: Agent Building: Irregular-Ops Rebooking Workflow

### Scenario

Northbeam Airlines runs an irregular-operations (IROPS) desk. When a flight is disrupted, affected passengers must be rebooked onto an alternate flight. Each passenger has provided a free-text note describing their specific travel needs.

Two specialist agents drive the rebooking decision:
- The **Needs-Interpreter** agent reads the passenger's free-text note and extracts their actual travel needs.
- The **Rebooking-Options** agent looks at available alternate flights and ranks the ones that work for this passenger.

Build the **orchestrator** that coordinates the two agents and makes a safe, final decision for one passenger.

### Task

1. Implement `decide()` in `src/orchestrator.py` to process one passenger at a time.
2. Write the **Rebooking-Options** agent's role prompt in `prompts/rebooking_agent.txt`.

The intended `decide()` flow:

- Ask the Needs-Interpreter agent to extract the passenger's needs.
- Validate the extracted needs before trusting them.
- Ask the Rebooking-Options agent for a ranked list of alternate flights using the validated needs.
- Independently check every proposed flight against the airline's hard constraints and the passenger's mandatory needs.
- Pick the best surviving alternate flight based on the airline's priority rules.

In practice, this also means completing the private helpers in `src/orchestrator.py` that still raise `NotImplementedError("Implement this method")` (listed below).

### Rules the Orchestrator Must Follow

1. **Validate the request.** Verify that the passenger and disruption event are valid before processing.
2. **Validate the needs.** Check that the interpreted needs are valid before relying on them. If they are invalid or if the agent's confidence falls below the configured minimum, log the rejection (in `rejected_needs`) but proceed with rebooking using only the airline's hard constraints (ignoring the passenger's mandatory needs).
3. **Check hard constraints.** Independently verify that every proposed alternate flight clears all airline hard constraints.
4. **Check mandatory needs.** Independently verify that every proposed alternate flight honors the passenger's mandatory needs (when enforced).
5. **Select a flight.** Choose the final flight using the provided priority config. If flights tie on all priority metrics, use the flight ID alphabetically as the final tie-breaker.
6. **Escalate when nothing survives.** Escalate the decision if no proposed flight clears the checks. If any flight failed the passenger's mandatory needs, escalate due to needs violation (`NEEDS_VIOLATION_ALL_OPTIONS`); otherwise, escalate due to hard constraint violations (`CONSTRAINT_VIOLATION_ALL_OPTIONS`).
7. **Decline vs. failure.** Distinguish between an honest decline from the agent (no flights qualify) and an agent failure.
8. **Retry once.** Retry an unavailable agent exactly once before escalating.
9. **Pass compensation through.** Attach the existing compensation figure to your decision without computing it.

### Output Contract

Input passed to `decide()` includes the **disruption event** (`DisruptionEvent`) and **passenger** (`PassengerRef`) objects.

Output returned by `decide()` (`RebookingDecision`, shown as JSON):

```json
{
  "passenger_id": "PSG-2002",
  "disrupted_flight_id": "NB201",
  "status": "option_selected",
  "chosen_option": {
    "flight_id": "NB482",
    "cabin_class": "economy",
    "connection_minutes": 0,
    "assistance_capable": true,
    "routing_tags": ["direct"],
    "arrival_local": "21:10",
    "connecting_airport": null
  },
  "compensation": {"tier": "cash_tier1", "amount": 150.0},
  "rejected_needs": null,
  "reason": "OPTION_SELECTED",
  "trace": [
    {"step": "needs_interpreter", "attempt": 1, "status": "success"},
    {"step": "rebooking_options", "attempt": 1, "status": "success"}
  ],
  "error": null
}
```

> Human Verified: the `flight_id` `"NB482"` is correct (also confirmed verbatim in `data/flights.json` from the portal screenshots). Its keys match the `CandidateFlight` dataclass.

- **Trace:** A full run records **one trace entry per attempt** made against either agent using the step names `"needs_interpreter"` and `"rebooking_options"`. The `status` inside the trace should be `"success"` or `"failure"`.
- **Status and reason:** The top-level `status` and `reason` strings must map to the provided enums.
- **Rejected needs:** If needs are rejected, `rejected_needs` should be an object containing the appropriate validation code (e.g., `{"code": "UNKNOWN_ASSISTANCE_CODE"}`).

From the provided `_escalate()` helper, `status` can be `"option_selected"`, `"escalated"`, or `"error"`. `"error"` is used only for `INVALID_REQUEST`.

### Provided Tools (Agents)

- **Needs-Interpreter:** reads a passenger's free-text context and returns their interpreted travel needs.
- **Rebooking-Options:** reads the disrupted itinerary, the passenger's cabin, the interpreted needs, and the candidate alternate flights, and returns its proposed alternates. **It runs on the role prompt you write.**

### Before You Submit

- Fill in `APPROACH.md` with your assumptions, tradeoffs, failure modes, and what you would change for production.
- Use the provided smoke tests to check your work. You can also add your own test cases if needed.

### Project Structure

```text
/projects/challenge
├── .pytest_cache/
├── .streamlit/
├── data/
│   ├── banned_routings.json     # read-only
│   ├── disruptions.json         # read-only
│   ├── flights.json             # read-only
│   ├── mct_table.json           # read-only; minimum connection time per airport
│   └── passengers.json          # read-only
├── prompts/
│   ├── needs_interpreter.txt    # read-only (Needs-Interpreter role prompt)
│   ├── prompt_guideline.md      # read-only guidance for writing prompts
│   └── rebooking_agent.txt      # TODO stub, candidate must write this
├── src/
│   ├── __pycache__/
│   ├── agents/
│   │   ├── needs_interpreter_agent.py  # NeedsInterpreterAgent
│   │   └── rebooking_options_agent.py  # RebookingOptionsAgent
│   ├── __init__.py
│   ├── llm.py                   # LLMClient (OpenAI wrapper)
│   ├── models.py                # dataclasses and enums
│   └── orchestrator.py          # RebookingOrchestrator, candidate implements
├── tests/
│   └── test_smoke.py            # 5 smoke tests
├── .gitattributes
├── .gitignore
├── .pylintrc
├── app.py                       # read-only Streamlit demo UI
├── APPROACH.md                  # candidate fills in
├── install.sh                   # read-only
├── README.md
├── requirements.txt
└── tests.sh                     # read-only; runs pytest
```

### Provided Documentation: `README.md` (Verbatim from Portal)

```markdown
# Irregular-Ops Rebooking Workflow

An orchestrator that coordinates a Needs-Interpreter agent and a Rebooking-Options agent to rebook a disrupted airline passenger, reconciling both agents' fallible outputs before selecting an alternate flight.

You have two deliverables:

- Implement `decide()` in `src/orchestrator.py`.
- Write the Rebooking-Options role prompt in `prompts/rebooking_agent.txt`. See `prompts/prompt_guideline.md` for what a good prompt covers, and keep the `{itinerary}`, `{candidates}`, and `{needs}` placeholders so the runtime can fill them in.

## Install
bash install.sh

## Test
bash tests.sh

You can add your own test cases to `tests/test_scratch.py` or create a new file under `tests/`. These tests are for your own feedback and do not affect your score.

## Run the app
streamlit run app.py --server.port 8000
```

### Provided Code: `src/models.py`

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Dict, List, Optional

# LEGAL_CABIN_CLASSES = {'economy', 'premium_economy', 'business', 'first'}  (reconstructed: exported & imported by orchestrator.py)


class ValidationCode(str, Enum):
    UNKNOWN_ASSISTANCE_CODE = "UNKNOWN_ASSISTANCE_CODE"
    OUT_OF_RANGE_FIELD = "OUT_OF_RANGE_FIELD"
    MALFORMED_NEEDS = "MALFORMED_NEEDS"


class Reason(str, Enum):
    OPTION_SELECTED = "OPTION_SELECTED"
    CONSTRAINT_VIOLATION_ALL_OPTIONS = "CONSTRAINT_VIOLATION_ALL_OPTIONS"
    NEEDS_VIOLATION_ALL_OPTIONS = "NEEDS_VIOLATION_ALL_OPTIONS"
    NO_VALID_OPTION = "NO_VALID_OPTION"
    AGENT_UNAVAILABLE = "AGENT_UNAVAILABLE"
    INVALID_REQUEST = "INVALID_REQUEST"


class ErrorCode(str, Enum):
    INVALID_REQUEST = "INVALID_REQUEST"


class AgentUnavailableError(Exception):
    pass


@dataclass
class RebookingConfig:
    cabin_rank: Dict[str, int]
    mct_by_airport: Dict[str, int]
    banned_routings: List[str]
    assistance_codes: List[str]
    selection_priority: List[str] = field(default_factory=lambda: [
        "earliest_arrival", "connection_minutes", "cabin_class_rank",
    ])
    tie_break: str = "flight_id"
    # ⚠️ min confidence threshold field, e.g. `min_confidence: float` (reconstructed: lines 41-43 off-screen;
    # Rule 2 refers to a "configured minimum" confidence, but the exact field name was not visible)


@dataclass
class DisruptionEvent:
    disrupted_flight_id: str
    origin: str
    destination: str
    compensation: Dict[str, Any]
    candidates: List[Dict[str, Any]] = field(default_factory=list)


@dataclass
class PassengerRef:
    passenger_id: str
    original_cabin: str
    context_text: str


@dataclass
class PassengerNeeds:
    assistance_code: Optional[str] = None
    mobility_assistance: bool = False
    needs_direct: bool = False
    latest_arrival_local: Optional[str] = None
    # min_cabin: Optional[str] = None  (reconstructed: lines 67-69 off-screen; required by REQUIRED_NEEDS_KEYS)
    # confidence: float = 0.0          (reconstructed)


@dataclass
class CandidateFlight:
    flight_id: str
    cabin_class: str
    connection_minutes: int
    assistance_capable: bool
    routing_tags: List[str]
    arrival_local: str
    connecting_airport: Optional[str] = None


@dataclass
class RebookingProposal:
    options: List[CandidateFlight] = field(default_factory=list)
    decline_reason: Optional[str] = None


@dataclass
class TraceEvent:
    step: str
    attempt: int
    status: str


@dataclass
class RebookingDecision:
    passenger_id: Optional[str]         # (reconstructed: off-screen, implied by _escalate)
    disrupted_flight_id: Optional[str]  # (reconstructed)
    status: str                         # (reconstructed)
    chosen_option: Optional[Dict[str, Any]]
    compensation: Optional[Dict[str, Any]]
    rejected_needs: Optional[Dict[str, Any]]
    reason: Optional[str]
    trace: List[TraceEvent] = field(default_factory=list)
    error: Optional[str] = None


@dataclass
class AgentRegistry:
    needs_interpreter: Any
    rebooking_options: Any
```

### Provided Code: `src/orchestrator.py` (starting state)

Methods marked **TODO** raised `NotImplementedError("Implement this method")`. The methods marked **provided** were already complete.

```python
from src.models import (
    AgentUnavailableError,
    CandidateFlight,
    ErrorCode,
    LEGAL_CABIN_CLASSES,
    PassengerNeeds,
    Reason,
    RebookingDecision,
    RebookingProposal,
    TraceEvent,
    ValidationCode,
)

REQUIRED_NEEDS_KEYS = {'assistance_code', 'needs_direct', 'latest_arrival_local', 'min_cabin', 'confidence'}
REQUIRED_OPTION_KEYS = {
    'flight_id', 'cabin_class', 'connection_minutes', 'assistance_capable', 'routing_tags', 'arrival_local',
}


class RebookingOrchestrator:

    def __init__(self, registry, config):       # provided
        self.registry = registry                # AgentRegistry
        self.config = config                    # RebookingConfig

    def decide(self, event, passenger):         # TODO: main entry point
        raise NotImplementedError("Implement this method")

    def _is_valid_request(self, event, passenger):  # TODO
        raise NotImplementedError("Implement this method")

    def _escalate(self, event, passenger, reason, trace, rejected_needs):  # provided
        status = 'escalated' if reason != Reason.INVALID_REQUEST.value else 'error'
        return RebookingDecision(
            passenger_id=getattr(passenger, 'passenger_id', None),
            disrupted_flight_id=getattr(event, 'disrupted_flight_id', None),
            status=status,
            chosen_option=None,
            compensation=getattr(event, 'compensation', None),
            rejected_needs=rejected_needs,
            reason=reason,
            trace=trace,
        )

    def _call_needs_interpreter(self, passenger, trace):                # TODO
        raise NotImplementedError("Implement this method")

    def _call_rebooking_options(self, event, passenger, needs, trace):  # TODO
        raise NotImplementedError("Implement this method")

    def _is_well_formed_proposal(self, raw):    # provided
        if not isinstance(raw, dict) or 'options' not in raw:
            return False
        options = raw['options']
        if not isinstance(options, list):
            return False
        if not options:
            return raw.get('decline_reason') == 'NO_VALID_OPTION'
        for option in options:
            if not isinstance(option, dict) or not REQUIRED_OPTION_KEYS.issubset(option.keys()):
                return False
        return True

    def _parse_proposal(self, raw):             # provided
        options = []
        for option in raw['options']:
            options.append(CandidateFlight(
                flight_id=option['flight_id'],
                cabin_class=option['cabin_class'],
                connection_minutes=option['connection_minutes'],
                assistance_capable=option['assistance_capable'],
                routing_tags=list(option['routing_tags']),
                arrival_local=option['arrival_local'],
                connecting_airport=option.get('connecting_airport'),
            ))
        return RebookingProposal(options=options, decline_reason=raw.get('decline_reason'))

    def _validate_needs(self, raw):             # TODO
        raise NotImplementedError("Implement this method")

    def _is_valid_time(self, value):            # provided: checks "HH:MM", 24-hour
        if not isinstance(value, str) or len(value) != 5 or value[2] != ':':
            return False
        hours, _, minutes = value.partition(':')
        if not (hours.isdigit() and minutes.isdigit()):
            return False
        return 0 <= int(hours) <= 23 and 0 <= int(minutes) <= 59

    def _passes_hard_constraints(self, option, event, passenger):  # TODO
        raise NotImplementedError("Implement this method")

    def _passes_mandatory_needs(self, option, needs):              # TODO
        raise NotImplementedError("Implement this method")

    def _select(self, survivors):                                  # TODO
        raise NotImplementedError("Implement this method")
```

#### Methods the Candidate Must Complete

| Method | Purpose (from the task rules) |
| --- | --- |
| `decide(event, passenger)` | Run the full workflow and return a `RebookingDecision` |
| `_is_valid_request(event, passenger)` | Rule 1: reject invalid passengers or events (`INVALID_REQUEST`, status `error`) |
| `_call_needs_interpreter(passenger, trace)` | Call the agent, retry once, log one `TraceEvent` per attempt |
| `_call_rebooking_options(event, passenger, needs, trace)` | Call the agent, retry once, log one trace per attempt; tell a malformed response apart from an honest `NO_VALID_OPTION` decline |
| `_validate_needs(raw)` | Rule 2: map problems to `MALFORMED_NEEDS`, `UNKNOWN_ASSISTANCE_CODE`, or `OUT_OF_RANGE_FIELD`; apply the minimum-confidence check |
| `_passes_hard_constraints(option, event, passenger)` | Rule 3: legal cabin class, valid arrival time, no banned routing, connection >= the airport's MCT, and so on |
| `_passes_mandatory_needs(option, needs)` | Rule 4: minimum cabin, direct-only, assistance capability, latest arrival time |
| `_select(survivors)` | Rule 5: order by `config.selection_priority`, then by `flight_id` alphabetically |

### Provided Code: `src/agents/rebooking_options_agent.py`

```python
class RebookingOptionsAgent:

    def __init__(self, llm_client=None, prompt_path=None):
        self._llm = llm_client or LLMClient()
        self._prompt_path = prompt_path or PROMPT_PATH  # prompts/rebooking_agent.txt

    def propose(self, itinerary, candidates, needs):
        with open(self._prompt_path, 'r', encoding='utf-8') as handle:
            prompt_template = handle.read()
        needs_payload = dataclasses.asdict(needs) if dataclasses.is_dataclass(needs) else needs
        prompt = prompt_template.format(
            itinerary=json.dumps(itinerary),
            candidates=json.dumps(candidates),
            needs=json.dumps(needs_payload),
        )
        try:
            raw_text = self._llm.complete(prompt)
        except Exception as exc:
            raise AgentUnavailableError('rebooking_options unavailable') from exc
        try:
            return json.loads(raw_text)
        except (json.JSONDecodeError, TypeError):
            return raw_text
```

Notes on this agent:
- The role prompt is filled in with `str.format`. It must use the placeholders `{itinerary}`, `{candidates}`, and `{needs}`. Any literal JSON braces must be escaped as `{{ }}`.
- The orchestrator must check the agent's output for well-formedness with `_is_well_formed_proposal`. An empty `options` list counts as an honest decline only when `decline_reason == "NO_VALID_OPTION"`.
- `NeedsInterpreterAgent` in `src/agents/needs_interpreter_agent.py` follows the same pattern, using `prompts/needs_interpreter.txt` and the `{context_text}` placeholder. ⚠️ Its exact method name was not visible in the screenshots.

### Provided Code: `src/llm.py`

```python
import os
from openai import OpenAI


class LLMClient:

    def __init__(self, model=None):
        self._client = OpenAI(
            api_key=os.environ.get('OPENAI_API_KEY'),
            base_url=os.environ.get('OPENAI_BASE_URL') or None,
        )
        self._model = model or os.environ.get('OPENAI_MODEL', 'gpt-4o-mini')

    def complete(self, prompt):
        response = self._client.chat.completions.create(
            model=self._model,
            messages=[{'role': 'user', 'content': prompt}],
            temperature=0,
        )
        return response.choices[0].message.content
```

### Provided Prompt: `prompts/needs_interpreter.txt`

```text
You are reading a free-text note an airline irregular-operations desk agent wrote after talking
to a disrupted passenger. Extract the passenger's travel needs.

Return exactly these fields:
- assistance_code: one of "WCHR", "WCHS", "WCHC" if the passenger mentions needing wheelchair or
  mobility assistance, else "NONE".
- needs_direct: true if the passenger says they cannot or will not take a connecting flight, else
  false.
- latest_arrival_local: the latest local arrival time the passenger mentions, in 24-hour "HH:MM"
  format, or null if no time is mentioned.
- min_cabin: the minimum cabin class the passenger mentions needing, one of "economy",
  "premium_economy", "business", "first", or null if not mentioned.
- confidence: your confidence in this interpretation, a number between 0 and 1.

Respond with only a JSON object of this exact shape, no other text:
{{"assistance_code": "WCHR" | "WCHS" | "WCHC" | "NONE", "needs_direct": true | false,
  "latest_arrival_local": "HH:MM" | null, "min_cabin": "economy" | "premium_economy" |
  "business" | "first" | null, "confidence": <0-1>}}

Passenger context:
{context_text}
```

> ⚠️ The interpreter may return `assistance_code: "NONE"` and `min_cabin: null`. The validator must decide whether these count as legal values.
>
> **Human Verified:** `ASSISTANCE_CODES` has `"NONE"` as an option (also confirmed verbatim in `app.py` from portal screenshot `20261204_203903.heic`: `ASSISTANCE_CODES = ['WCHR', 'WCHS', 'WCHC', 'NONE']`).

### Deliverable Stub: `prompts/rebooking_agent.txt`

This file shipped with a `TODO` stub. The candidate must replace it with the Rebooking-Options role prompt, using `prompts/prompt_guideline.md` as guidance. A smoke test fails if the stub is left unchanged (see below).

### Provided Code: `app.py` (Streamlit demo, partial)

```python
import json
import streamlit as st

from src.agents.needs_interpreter_agent import NeedsInterpreterAgent
from src.agents.rebooking_options_agent import RebookingOptionsAgent
from src.models import AgentRegistry, DisruptionEvent, PassengerRef, RebookingConfig
from src.orchestrator import RebookingOrchestrator

st.set_page_config(page_title='Irregular-Ops Rebooking Workflow', layout='wide')

CABIN_RANK = {'economy': 1, 'premium_economy': 2, 'business': 3, 'first': 4}
ASSISTANCE_CODES = ['WCHR', 'WCHS', 'WCHC', 'NONE']


@st.cache_data
def load_json(path, default):
    try:
        with open(path, 'r', encoding='utf-8') as handle:
            return json.load(handle)
    except FileNotFoundError:
        return default


disruptions = load_json('data/disruptions.json', [])
passengers = load_json('data/passengers.json', [])
flights = load_json('data/flights.json', {})
mct_by_airport = load_json('data/mct_table.json', {})
banned_routings = load_json('data/banned_routings.json', [])

st.title('Irregular-Ops Rebooking Workflow')
st.caption('Northbeam Airlines IROPS desk demo - runs the Needs-Interpreter and Rebooking-Options agents live.')

with st.sidebar:
    st.header('Scenario')
    disruption_ids = [item['disrupted_flight_id'] for item in disruptions]
    selected_disruption_id = st.selectbox('Disrupted flight', disruption_ids)
    disruption = next(item for item in disruptions if item['disrupted_flight_id'] == selected_disruption_id)

    matching_passengers = [item for item in passengers if item['disrupted_flight_id'] == selected_disruption_id]
    passenger_ids = [item['passenger_id'] for item in matching_passengers] or [item['passenger_id'] for item in passengers]
    selected_passenger_id = st.selectbox('Passenger', passenger_ids)
    passenger_record = next(item for item in passengers if item['passenger_id'] == selected_passenger_id)
    # ... rest not visible: builds RebookingConfig, AgentRegistry, RebookingOrchestrator,
    #     calls decide() and renders the decision
```

### Provided Data

#### `data/banned_routings.json` (verbatim from portal)

```json
["CONGESTED_HUB", "WEATHER_HOLD_CORRIDOR"]
```

#### `data/mct_table.json` (minimum connection time per airport, in minutes — verbatim)

```json
{
  "ORD": 45,
  "DFW": 50,
  "ATL": 40,
  "LGA": 35,
  "DEN": 45
}
```

#### `data/disruptions.json` (`NB210`–`NB250` verbatim from portal; `NB201` compensation from Output Contract)

```json
[
  {
    "disrupted_flight_id": "NB201",
    "origin": "ORD",
    "destination": "LGA",
    "compensation": {"tier": "cash_tier1", "amount": 150.0}
  },
  {
    "disrupted_flight_id": "NB210",
    "origin": "DFW",
    "destination": "ATL",
    "compensation": {"tier": "cash_tier2", "amount": 300.0}
  },
  {
    "disrupted_flight_id": "NB220",
    "origin": "ATL",
    "destination": "ORD",
    "compensation": {"tier": "voucher", "amount": 100.0}
  },
  {
    "disrupted_flight_id": "NB230",
    "origin": "LGA",
    "destination": "DEN",
    "compensation": {"tier": "cash_tier1", "amount": 150.0}
  },
  {
    "disrupted_flight_id": "NB240",
    "origin": "DEN",
    "destination": "DFW",
    "compensation": {"tier": "cash_tier3", "amount": 450.0}
  },
  {
    "disrupted_flight_id": "NB250",
    "origin": "ORD",
    "destination": "DFW",
    "compensation": {"tier": "voucher", "amount": 75.0}
  }
]
```

> ⚠️ Lines 1–7 of `data/disruptions.json` (`NB201`) were scrolled off-screen; `NB201`'s `compensation` (`{"tier": "cash_tier1", "amount": 150.0}`) is confirmed from the Output Contract, while `origin`/`destination` (`"ORD"`/`"LGA"`) are *(reconstructed)*.

#### `data/flights.json` (verbatim from portal)

```json
{
  "NB201": [
    {"flight_id": "NB482", "cabin_class": "economy", "connection_minutes": 0, "assistance_capable": true, "routing_tags": ["direct"], "arrival_local": "21:10", "connecting_airport": null},
    {"flight_id": "NB483", "cabin_class": "economy", "connection_minutes": 30, "assistance_capable": false, "routing_tags": ["connecting"], "arrival_local": "19:45", "connecting_airport": "ORD"}
  ],
  "NB210": [
    {"flight_id": "NB512", "cabin_class": "business", "connection_minutes": 60, "assistance_capable": true, "routing_tags": ["connecting"], "arrival_local": "20:15", "connecting_airport": "DFW"},
    {"flight_id": "NB513", "cabin_class": "business", "connection_minutes": 0, "assistance_capable": true, "routing_tags": ["direct"], "arrival_local": "19:50", "connecting_airport": null},
    {"flight_id": "NB514", "cabin_class": "premium_economy", "connection_minutes": 40, "assistance_capable": true, "routing_tags": ["connecting"], "arrival_local": "20:00", "connecting_airport": "DFW"}
  ],
  "NB220": [
    {"flight_id": "NB601", "cabin_class": "premium_economy", "connection_minutes": 39, "assistance_capable": true, "routing_tags": ["connecting"], "arrival_local": "22:00", "connecting_airport": "ATL"},
    {"flight_id": "NB602", "cabin_class": "economy", "connection_minutes": 0, "assistance_capable": true, "routing_tags": ["direct"], "arrival_local": "21:30", "connecting_airport": null}
  ],
  "NB230": [
    {"flight_id": "NB701", "cabin_class": "economy", "connection_minutes": 0, "assistance_capable": true, "routing_tags": ["direct"], "arrival_local": "23:00", "connecting_airport": null},
    {"flight_id": "NB702", "cabin_class": "economy", "connection_minutes": 50, "assistance_capable": true, "routing_tags": ["connecting"], "arrival_local": "21:15", "connecting_airport": "DEN"}
  ],
  "NB240": [
    {"flight_id": "NB801", "cabin_class": "first", "connection_minutes": 0, "assistance_capable": true, "routing_tags": ["direct"], "arrival_local": "17:40", "connecting_airport": null},
    {"flight_id": "NB802", "cabin_class": "business", "connection_minutes": 55, "assistance_capable": true, "routing_tags": ["connecting", "CONGESTED_HUB"], "arrival_local": "16:50", "connecting_airport": "DFW"}
  ],
  "NB250": [
    {"flight_id": "NB901", "cabin_class": "business", "connection_minutes": 44, "assistance_capable": true, "routing_tags": ["connecting"], "arrival_local": "17:30", "connecting_airport": "ORD"}
  ]
}
```

> ⚠️ `NB250` ended with a trailing comma after `NB901` on line 24 of `flights.json`, so at least one additional candidate flight under `NB250` was below the visible viewport.

#### `data/passengers.json` (visible records)

| `passenger_id` | `original_cabin` | `disrupted_flight_id` | `context_text` |
| --- | --- | --- | --- |
| `PSG-2001` | `economy` | `NB201` | `"I use a wheelchair and will need assistance boarding and deplaning."` |
| `PSG-2002` | `economy` | `NB201` | `"No special requests, anything works for me."` |
| `PSG-2003` | `business` | `NB210` | `"I have a connecting train and cannot arrive later than 20:30."` |
| `PSG-2004` | `economy` | `NB210` | *(not visible)* |
| `PSG-2005` *(inferred)* | *(not visible)* | `NB220` | `"Hard to say much, note is pretty vague about what they need."` |
| `PSG-2006` | `economy` | `NB220` | `"Travelling with an elderly parent who needs a wheelchair at the gate."` |
| `PSG-2007` | `economy` | `NB230` | `"Direct flight only, will not accept any connections."` |
| `PSG-2008` | `first` | `NB240` | `"No particular requirements, just wants to get to Dallas today."` |

*(Line 50 of `data/passengers.json` opened another `{` object below `PSG-2008`, likely corresponding to `NB250`.)*

These records exercise specific scenarios: wheelchair assistance, no needs, a latest-arrival limit, vague notes with low confidence, direct-only travel, and a premium cabin.

### Smoke Tests: `tests/test_smoke.py`

`tests.sh` runs `pytest` (`Python 3.12.3`, `pytest-9.2.0`, `pluggy-1.7.0`, `anyio-4.9.0`). It **collected 5 items**, and all 5 failed against the starting boilerplate (`FFFFF`). One test that was visible:

```python
def test_v5_rebooking_prompt_deliverable_is_written():
    prompt_text = REBOOKING_PROMPT_PATH.read_text(encoding='utf-8')
    assert prompt_text.strip() != REBOOKING_PROMPT_STUB, (
        'Write the Rebooking-Options role prompt in prompts/rebooking_agent.txt; '
        'the shipped TODO stub is not a submission.'
    )
```

The other four tests were not visible. They most likely cover `decide()` behaviour: the selected option and output contract, needs rejection, escalation reasons, and retry/trace handling.

### Summary of What the Candidate Had to Deliver (Q2)

1. `src/orchestrator.py`: implement `decide()` and all `NotImplementedError` helpers so they follow the 9 rules and the output contract.
2. `prompts/rebooking_agent.txt`: write the Rebooking-Options role prompt. It must use the `{itinerary}`, `{candidates}`, and `{needs}` placeholders and return strict JSON (`{"options": [...], "decline_reason": ...}`) with the required option keys.
3. `APPROACH.md`: document assumptions, trade-offs, failure modes, and production changes.
4. (Optional) add test cases, then make the `tests.sh` smoke tests pass.
