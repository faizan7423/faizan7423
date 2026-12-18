[← Faizan Shafi](../README.md) &nbsp; / &nbsp; AppSec

# Why the first weakness ID matters

One advisory in an npm v6 or Yarn Classic report can list two Common Weakness Enumeration (CWE) IDs in one string. In [DefectDojo issue #17230](https://github.com/DefectDojo/django-DefectDojo/issues/17230), that string could stop the entire report from importing.

## The small input that made it obvious

The [shared helper](https://github.com/DefectDojo/django-DefectDojo/blob/6cd05c90cc057ad7b1214d3bddb24fb38f34cb04/dojo/tools/utils.py#L78-L106) removed the first `CWE-` prefix and tried to convert the rest to one integer. For the npm example, that left `400, CWE-1333`. Both new parser tests raised `ValueError` on the unchanged implementation.

My local patch splits the comma-separated form and uses the existing `cwe_number` converter on each entry. The first retained number becomes primary.

| Fixture | Input | Primary | Ordered list |
| --- | --- | --- | --- |
| npm v6 | `CWE-400, CWE-1333` | 400 | `[400, 1333]` |
| Yarn Classic | `CWE-94,CWE-77` | 94 | `[94, 77]` |

The second input does two jobs. It has no space after the comma, and the larger number comes first. A parser that sorted the IDs would pass a set comparison and still pick the wrong primary. These are the assertions in the Yarn test.

```python
self.assertEqual(1, len(findings))
self.assertEqual(94, findings[0].cwe)
self.assertEqual([94, 77], findings[0].unsaved_cwes)
```

## Did both findings reach the database?

I put a separate, single-CWE advisory in each report. After importing through Django’s test client, I checked the stored relationships and read the findings back through the API. Both reports retained the pair and the separate finding.

The local run on the [tested revision](https://github.com/DefectDojo/django-DefectDojo/commit/6cd05c90cc057ad7b1214d3bddb24fb38f34cb04) passed 62 selected Django tests and both mixed-report API checks. This covers the initial import.

## What happened on a second scan

I kept reimport separate. On an [earlier baseline](https://github.com/DefectDojo/django-DefectDojo/commit/0b8d5dd34679d8a132be47b5b631d96361895b81), I used already-supported array inputs to take comma parsing out of the experiment.

In a synthetic 24-finding run, reimporting an identical report dropped all 24 secondary relationships. A separate local change kept all 48 links. I then changed one secondary ID and verified that only that finding changed. Keeping everything unconditionally would have passed the first test and failed the second.

One question I’d take to maintainers is what should happen when a scanner changes the primary classification on an existing finding. Those repeat-scan tests don’t settle that policy.

[Back to profile](../README.md)
