<p align="center"><img src="assets/logo.svg" alt="node-modules-black-hole" width="720"></p>

**Every node_modules eating your disk.**

The heaviest object in the universe is a `node_modules` folder from a tutorial you followed in 2024. This tool scans your code folder, finds every one, totals the gigabytes, counts the files and packages, finds the longest untouched, and estimates what you could reclaim from projects you have not opened in 6 months. In copies of Doom, for scale.

**It deletes nothing.** There is no delete flag, on purpose, and the test suite fails if delete code ever appears. Report only. `npm install` can always bring them back, which is exactly the problem.

![Example card](examples/black-hole-card.svg)

## Run it

```bash
git clone https://github.com/muditgauniyaal/node-modules-black-hole
cd node-modules-black-hole
python3 node_modules_black_hole.py ~/code
python3 node_modules_black_hole.py --demo   # fictional black holes
```

Or install it:

```bash
pipx install git+https://github.com/muditgauniyaal/node-modules-black-hole
node-modules-black-hole ~ --depth 5 --include-others
```

Python 3.10+, zero dependencies. `--include-others` also counts `.venv`, `target`, `.next`, `Pods` and `__pycache__`, the lesser black holes. `--markdown`, `--json` and `--card` work as usual.

```text
  🕳️ NODE-MODULES-BLACK-HOLE  -  6 folders, 11.9 GB

  Verdict: A few hungry folders. Manageable, for now.
  That is 5.4 copies of Doom (1993), or about 3,046 phone photos.
  462,031 files, 4,008 packages. Untouched 6+ months: 5 folders,
  10.5 GB reclaimable (report only).
```

Demo projects are fictional. Yours are heavier.

## Privacy

Local only. There is no server, no account, no telemetry and no network call in this tool. Nothing you run it on is uploaded, stored, logged or seen by anyone but you. The only file it ever writes is a card you explicitly ask for with `--card`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Disclaimer

Provided "as is", without warranty of any kind. This is a small open-source tool for information and entertainment; sizes are measured from your filesystem and reclaimable figures are estimates, not advice. The author is not responsible for anything that follows from using it: not for decisions you make, conclusions you draw, folders you choose to delete afterwards, data you lose, or outcomes of any kind. You use it entirely at your own risk. Check a project still installs before you delete its dependencies. Some of those packages no longer exist.

## Support

If this was useful or made you laugh, there is a tip jar at [ko-fi.com/muditgauniyaal](https://ko-fi.com/muditgauniyaal).

MIT. Roast responsibly.
