# CS411 Spring 2027 · Lab 9: MapReduce Log Analyzer

Read the included handout. Complete the TODOs in `map.go`, `reduce.go`, and `coordinator.go`. `sequential.go` is a included independent baseline; the CLI injects a retry of the first map task.

```sh
go test ./...
go run ./cmd/analyzer data/access.log
```

The unchanged starter builds but fails the public trace and retry tests. The included tests don't cover every case, so try a few of your own.

## Getting your own copy

Make your own copy with **Use this template** (create it under your own account), clone it, and do all your work there. Before you push, run `git remote -v` and make sure `origin` is your repo, not this one.

No template button? Create an empty repo on your account and run:

```sh
git clone https://github.com/CS-USI/cs411-2027sp-lab09-mapreduce-log-analyzer.git
cd cs411-2027sp-lab09-mapreduce-log-analyzer
git remote rename origin upstream
git remote add origin <your-empty-repo-url>
git push -u origin HEAD
```

Submit your repo URL and everything the handout asks for on Blackboard.

