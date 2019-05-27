# Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/users/:userId`
  + `ProfileComponent`
  + `Project`
    + `CreatedProjectIndexItem`
    + `BackedProjectIndexItem`
+ `/project/new`
  + `ProjectForm`
+ `/projects/:projectId`
  + `ProjectShow`
    + `ProjectVideo`
    + `ProjectStats`
    + `ProjectCampaign`
       + `CampaignRewards`
       + `CampaignDescription`
    + `ProjectFAQs`
+ `/projects/:projectId/edit`
  + `ProjectForm`
+ `/categories/:categoryId`
  + `Project`
    + `CategoryProjectsIndexItem`
