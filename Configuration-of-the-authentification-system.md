This section describes the steps you need to take in order to achieve the following goals:
* Users are able to upload videos via the block.
* Moodle automatically sets the correct ACLs.
* Users can be authenticated via LTI to watch the videos of a respective course.

These steps make it necessary that different concepts of authentication and authorization are in place and configured correctly.

# How does the authentication and authorization work

## How is it possible that a user can upload videos via the block

For this aspect the user is not authenticated directly within the opencast system.
You need to configure an API user in opencast, which is then configured within the administration settings of tool_opencast.
This API user, needs to have the ROLEs in Opencast to use multiple API endpoints. It does generally not need `ROLE_ADMIN`. However, if you want to use new features of block_opencast with an old opencast version, `ROLE_ADMIN` might still be required.
Additionally, the API user needs to have a role, such as, `ROLE_GROUP_MH_DEFAULT_ORG_EXTERNAL_APPLICATIONS`.
The same role has to be added in the block_opencast settings to the list of ACLs with read and write privileges to make sure that the API user has write privileges to all series created by the block_openast.
