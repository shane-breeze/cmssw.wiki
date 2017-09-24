# Setup

## CMSSW

Checkout CMSSW 94X and enter its environment:

```
cmsrel CMSSW_9_4_0_pre1
cd CMSSW_9_4_0_pre1/src
cmsenv
```

Specify a `CMSSW_GIT_REFERENCE` to speed-up the initialisation of the git repo:

```
export CMSSW_GIT_REFERENCE=/cvmfs/cms.cern.ch/cmssw.git.daily
```

and initialise:

```
git cms-init
```

Add the relevant remotes and git-fetch them:

```
git remote add upstream git@github.com:shane-breeze/cmssw.git
git fetch upstream
```

## Sparse checkout

Specify the subdirectories to checkout:

```
cat >> .git/info/sparse-checkout <<EOF
.gitignore
PhysicsTools/NanoAOD
DataFormats/NanoAOD
EOF
```

Enable git-sparse-checkout:

```
git config core.sparsecheckout true
```

Checkout the 94X branch for NanoAOD:

```
git checkout nano_94X
```

Compile your CMSSW work area:

```
scram b -j 9
```

## Running locally

Move into the correct directory:

```
cd $CMSSW_BASE/src/PhysicsTools/NanoAOD/test
```

Run a local test job using:

```
cmsRun -e -j info.xml nano_cfg.py
```


## Submit through CRAB
Move into the correct directory:

```
cd $CMSSW_BASE/src/PhysicsTools/NanoAOD/test
```

Run jobs on the grid using:

```
crab submit -c crab_data.py
```