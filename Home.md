# JobCockpit

JobCockpit replaces the job manager of Enigma2 with one that keeps its jobs. Downloads, recordings of the timeshift, the AutoTimer and other background jobs are listed in one screen with their status and progress, also after they have ended, and you can abort, remove and clean up jobs there.

![Job management](pic1.jpg)

## Pages

| Page | Content |
|---|---|
| [User Guide](User-Guide) | Installation, opening the job screen, what the list shows, the keys, and troubleshooting |
| [For plugin authors](Plugin-Authors) | How a plugin adds its jobs, keeps them after they end, runs them in parallel to other plugins and opens the job screen |

## At a glance

- Jobs stay in the list after they have finished or failed, until you clean them up.
- Every plugin can have a job manager of its own. Jobs of different plugins run in parallel, and each plugin can show just its own jobs.
- One list for the jobs of all plugins, with the name, the state, a progress bar and the percentage of each job.
- Abort the running job, abort all jobs, remove the waiting jobs, or clean up the finished and failed ones, each with one key.
