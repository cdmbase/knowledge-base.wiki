# Using a github repo as a helm repo

#### clone you REPO and package the charts
```
$ cd $REPO_PATH
$ helm package $YOUR_CHART_PATH/
$ helm repo index --url https://TOKEN@raw.githubusercontent.com/USER/REPO/BRANCH .
$ git add .
$ git commit -m 'adding helm repo'
$ git push
```

#### To add any new chart or update chart
```
$ helm package $YOUR_CHART_PATH/
$ helm repo index --url https://TOKEN@raw.githubusercontent.com/USER/REPO/BRANCH .
$ git add .
$ git commit -m 'New chart version'
$ git push
```

#### For using the chart
```
$ helm repo add REPO_NAME https://TOKEN@raw.githubusercontent.com/USER/REPO/BRANCH
$ helm repo update
```