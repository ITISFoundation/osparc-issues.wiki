
# Release v1.37.0

- Releases latest **staging_vaporwave_X** -> **production** 
- Target  date for the release:
	-> ~~MONDAY~~  (TN unexpected review)
	-> ~~TUESDAY~~ (v1.36+v1.35 failed: remains 1.34.6) 
	-> ==MONDAY (Oct 10)==


## Prepare staging
- [x] apply hotfixes already in production and call vaporwave_2 ,[OM]+[PC] (Th)
- [x] apply hotfix AWS and call vaporwave_3  [PC]-[ANE]  (Th)
- [ ] target ==vaporwave_4==  [PC]-[ANE] (before Fri)
	- [🔨 Fix/gh-actions scripts for release  workflow](https://github.com/ITISFoundation/osparc-simcore/pull/3414)
	- [♻️ Visualise body in stacktraces from S3 HTTP errors](https://github.com/ITISFoundation/osparc-simcore/pull/3409)
	-  dy-volume scripts/changes...?

## Check changelog
See [changelogs](https://github.com/ITISFoundation/osparc-simcore/releases) 
- [x] review changelog of staging [EI]+[PC] (Thu/Fri)

## Check ⚠️devops
- [x] review and prepare (⚠️ devops)  [ALL]+[DK]  (Thu/Fri)
	- assess whether announcement necessary (e.g. logout?)
	- assess when is the most confortable time to do release -> when on Tuesday?
- [ ] review outcome from dy-volumes issue 🚨 !!!
	  
## Test assessment: e2e-testing
- [x] [ANE] (Thu/Fri/Mon)
- [ ] [OM]-[EI] (Wed/Thr/Fri)
		- no show-stoppers
		- dask scheduler issue [#15](https://git.speag.com/oSparc/e2e-testing/-/issues/5)

## Test assessment: targeted-testing
- [x] **targeted-testing** [EI] (Thu/Fri/Mon)
	- [x] DEVELOPERS: check feedback in PR by [EI]
	- [x] 🚨  [♻️🐛 director-v2 sidecar tracking fixes (🚨⚠️ devops)](https://github.com/ITISFoundation/osparc-simcore/pull/3272#top)#3272
		-  [Monitor and alert of number of dy-volumens left in deploys
#3407](https://github.com/ITISFoundation/osparc-simcore/issues/3407)
		- [Add CLI for manual graceful shutdown of failing dy-services
#3406](https://github.com/ITISFoundation/osparc-simcore/issues/3406)



## Test assessment: user testing
- [x] **user-testing**  [TN] (Fri)
    - no show-stoppers
    - [ ] need to follow up with non-blocking issues (video) [PC]

## Releasing 
- Release has to be done **by at least two people**
- ==Release assessment==
	- [ ] check successfully deployed
		- check image label for commit ID
		- ...
	- [ ] update changelog (see outcome from *check changelog*)


