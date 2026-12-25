# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

`ttcal` is a calendar library (originally from TikTok) with classes for
days, weeks, months, quarters, years, durations and periods, built on
`datetime`. It has no runtime dependencies. It lives on GitHub
(`datakortet/ttcal`) and is published to PyPI; in /srv it sits at
`lib/core/ttcal`.

## Common Usage

```python
from ttcal import *

today = Today()
day = Day(2024, 2, 29)
month = Month(2024, 2)
year = Year(2024)
week = Week.weeknum(15, 2024)
quarter = Quarter(2024, 1)

day + 7                    # 7 days later
day + Period(months=2)     # month arithmetic, clamps to month end
month + 3                  # Month(2024, 5)
year + 1                   # Year(2025)

Day.parse('2024-02-29')    # also dd/mm/yyyy, dd.mm.yyyy, ddmmyyyy
Month.parse('2024-02')     # also '202402'
Duration.parse('2d 3:30:00')   # 51:30:00; also HHH:MM:SS, weeks

month.first, month.last    # Day objects
month.rangetuple()         # (datetime start, datetime end), half-open
month.between_tuple()      # closed interval for SQL BETWEEN
month.format('F Y')        # 'Februar 2024'

year.Q1                    # [Month(2024, 1), Month(2024, 2), Month(2024, 3)]
year.H1                    # first six months
year.january               # Month(2024, 1)
year.december(25)          # Day(2024, 12, 25)
```

## Core Architecture

Classes, all in `ttcal/` and exported from `ttcal/__init__.py`:

- **Day** (`day.py`): subclass of `datetime.date`. Has a `membermonth`
  attribute for the month display it belongs to (see Quirks).
- **Days** (`day.py`): list of contiguous days with `.first`, `.last`,
  `.middle`, `.between_tuple()`.
- **Today** (`day.py`): `Day` for the current date.
- **Week** (`week.py`): ISO week; belongs to the ISO year.
- **Month** (`month.py`): calendar month made of weeks; calling it with a
  day number returns that `Day`.
- **Quarter** (`quarter.py`): calendar quarter.
- **Year** (`year.py`): `.Q1`-`.Q4`, `.H1`/`.H2`, `.january`-`.december`.
- **Duration** / **Period** (`duration.py`): `Duration` is a
  `timedelta` subclass; `Period` is months/years of variable length.
  `Day(2024, 1, 31) + Period(months=1)` gives `Day(2024, 2, 29)`.

### Design patterns

1. **Late property binding** breaks circular imports: `Day.Month`
   (`month.py`), `Day.week` (`week.py`), `Day.Year` and `Month.Year`
   (`year.py`) are attached at the bottom of those modules.
2. **Range semantics**: the classes share `.first`, `.last`, `.middle`,
   `.rangetuple()` (half-open) and `.between_tuple()` (closed). Comparison
   uses interval overlap: `Month(2024, 3) == Day(2024, 3, 5)` is true.
3. **idtags**: string ids usable in URLs. `Day.idtag` is a property, the
   others are methods.
   - Day: `d{year}{month:02d}{day:02d}{membermonth:02d}`, e.g. `d2023070207`
   - Week: `w{year}{num}` (no padding), e.g. `w20231`
   - Month: `m{year}{month}` (no padding), e.g. `m20237`
   - Quarter: `q{year}{quarter}`, e.g. `q20231`
   - Year: `y{year}`, e.g. `y2023`
   Each class has `.from_idtag(tag)`; the top-level `from_idtag(tag)` picks
   the class from the first letter.
4. **Formatting**: `.format(fmt)` with Django-style codes, e.g.
   `Day.format('Y-m-d')`.

`calfns.py` has `chop(it, n)`, `isoweek(year, week)`, `rangetuple(x)` and
`rangecmp(a, b)`. `day.py` has `fstr`, a `str` with positional `split`
(`fstr('d2008022002').split(1, 5, 7, 9)` ->
`['d', '2008', '02', '20', '02']`), used to parse idtags.

`ttcal/templatetags/ttcal_tags.py` has the Django template filters
`surround`, `chop_at_now`, `previous` and `is_current`.

## Development Commands

```bash
dk testpackage                                   # package venv (ttcal314 etc.)
/srv/venv/ttcal314/Scripts/pytest.exe -vv --cov=ttcal tests
/srv/venv/ttcal314/Scripts/pytest.exe tests/test_ttcal_day.py::test_name -v

flake8 ttcal/** --max-line-length=199            # what CI runs
dk pylint
```

Tests need Django only for the template tags: `tests/conftest.py` calls
`settings.configure()`. `requirements.txt` pins Django. `.coveragerc`
enables branch coverage with no `fail_under` gate. Test files are named
after the modules (`test_ttcal_day.py`, `test_ttcal_month.py`, ...).

`tasks.py` defines invoke tasks from `dktasklib`: `version`, `upversion`,
`docs`, `publish`.

## CI/CD

- GitHub Actions (`.github/workflows/ci-cd.yml`): flake8 on Python 3.13,
  pytest on 3.13 and 3.14, PyPI upload and GitHub release on `v*` tags.
- `.gitlab-ci.yml` has only a manual `deploy_code` job that runs `dk pkg`
  and `git pull`s `/srv/lib/core/ttcal` on geralt.

The version is in `setup.py`, `ttcal/__init__.py` and `dkbuild.yml`; keep
them in step.

## Quirks

1. **Norwegian names**: `Day.day_name` (`'mandag'`...) and
   `Month.month_name` (`'Januar'`...) are Norwegian.
2. **ISO weeks**: week 1 contains January 4th, weeks can span years, and
   Thursday decides a week's ISO year.
3. **Member month**: days in a month's weeks keep the `membermonth` of the
   month that created them, so a week spanning two months renders in the
   right calendar grid. It is part of the Day idtag.

`STATUS.md`, `TODO.md`, `TASKS.md` and `SUMMARIES.md` are notes from a
2025-11 session (they still say version 2.0.5). `STYLEGUIDE.md` is this
repo's own style guide (an older variant of `/srv/STYLEGUIDE.md`).
