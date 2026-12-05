# Advanced Algorithms — Topic 9: MAPF

Four member repositories are kept as Git submodules. The integrated entry point,
independent audit, measured experiment and report generator live in
[`multi_agent_path`](multi_agent_path/README.md).

For a Git checkout, run `git submodule update --init --recursive` first.
The technical archive already includes the source directories.

```bash
cd multi_agent_path
bash scripts/build.sh --integrations
./build-team/group_solver --help
```

The group solver combines TV1 Space-Time A*, TV3 conflict/MDD selection, TV2 ECBS,
and TV4 independent validation/Bypass integration. The older TV1 standalone CLI
still exposes a placeholder high-level solver; use `group_solver` for the integrated
experiment. Namespace isolation is generated in the build directory instead of
linking incompatible definitions of `mapf::Instance`.

The teacher's actual assignment is Advanced Algorithms, Topic 9, sections 3.2,
3.3, 4.3, 5.3-5.4 and 6.1-6.2. The six-week team plan is not the authoritative
rubric. Suggested sources include Stern et al. (SoCS 2019), Sharon et al. (AIJ
2015), and Li, Ruml and Koenig (AAAI 2021). The report cites these and explains
why low-density experiments are not a reproduction of the EECBS paper's hard cases.

Reproduction, report and delivery commands are in the TV4 README. Real presentation
video, confirmed member names/contribution percentages and the final LMS deadline
remain team responsibilities. Automated checks do not fabricate those approvals.
