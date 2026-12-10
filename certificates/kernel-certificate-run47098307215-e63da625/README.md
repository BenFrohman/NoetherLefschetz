# Official CI kernel certificate: run 47098307215 on commit e63da625

`kernel-certificate-run47098307215.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15714577528) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/NoetherLefschetz/actions/runs/47098307215 (conclusion: success)
- Commit: e63da62591e8c9f389c993d5afd8cbe4df4a0205 (main, "Merge pull request #9 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 05:41 CT (11:41 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: 35306468371477184fef99690cd4b9c7d8feb1c8699f9412b686942a425fdc2a

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at e63da625 are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.34.0`
- build.log: `Build completed successfully (4 jobs).`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 10 theorems in 2 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 2 of 2 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43953915314) are unchanged and kept as history.
