## 1. Start a release request
![start_a_request_request](https://cloud.githubusercontent.com/assets/1108303/10667040/1fdef174-78cd-11e5-83c5-2f338e085ce1.gif)

## 2. Fill in release info
- `Release` should be the name of PB story. Better to use existing release name, only create new one when it's not there. It will help us to track the deployments of release.
- `Summary` summarise the release. If you edit the existing description, it will get updated.
![release_info](https://cloud.githubusercontent.com/assets/1108303/10667180/e35f4478-78cd-11e5-86ab-9b32fa2f9521.gif)

## 3. Fill in deployment info
- `environment` is the environment the deployment should go. Choose from the dropdown
- `notification_list` is to specify what channels / who to notify in Slack
![deployment_info](https://cloud.githubusercontent.com/assets/1108303/10667717/aa7cc010-78d0-11e5-8f75-de1d35030e89.gif)

## 4. Add projects
- The green `+` button allows to add more project form
- `Repository` is the name of the app repository. E.g. wld-service-conformity
- `Branch` the name of the branch. Once the repository is specified, the branches will be pulled from database. If the target branch is not in the list, click on `Sync Github` to get the latest active branches.
- `SHA` the SHA of the selected branch. ReleaseHub automatically get the latest SHA from github.
- `Deployment instructions` self-explain. It supports markdown syntax.
- `Rollback instructions` self-explain. It supports markdown syntax.
![projects_info](https://cloud.githubusercontent.com/assets/1108303/10667839/7679ee68-78d1-11e5-92aa-5935d29619c7.gif)

## 5. Submit