# Harbor retention script

`main.py`:

- Sets on **every** project a retention policy that keeps only artifacts pushed in the last day, untagged included. Replaces the existing policy. Schedule: `0 0 7 * * 1-5`.
- Creates the projects listed in `project_names`. Edit the list before the run.

```bash
python3 -m venv .venv
.venv/bin/pip install harborapi
.venv/bin/python main.py --url https://<harbor-host>/api/v2.0 --username <user> --secret <password>
```
