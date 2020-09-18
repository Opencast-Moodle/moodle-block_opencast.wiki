This section describes the steps you need to take in order to achieve the following goals:
* Users are able to upload videos via the block.
* Moodle automatically sets the correct ACLs.
* Users can be authenticated via LTI to watch the videos of a respective course.

These steps make it necessary that different concepts of authentication and authorization are in place and configured correctly.

# How does the authentication and authorization work

## How is it possible that a user can upload videos via the block?

For this aspect the user is not authenticated directly within the opencast system.
You need to configure an API user in opencast, which is then configured within the administration settings of tool_opencast.
This API user, needs to have the ROLEs in Opencast to use multiple API endpoints. It does generally not need `ROLE_ADMIN`. However, if you want to use new features of block_opencast with an old opencast version, `ROLE_ADMIN` might still be required.
Additionally, the API user needs to have a role, such as, `ROLE_GROUP_MH_DEFAULT_ORG_EXTERNAL_APPLICATIONS`.
The same role has to be added in the block_opencast settings to the list of ACLs with read and write privileges to make sure that the API user has write privileges to all series created by the block_openast.

## How can a user watch an uploaded video?

In order that a student or a teacher is able to watch a video the following authentication/authorization chain is used:
1. The user is authenticated via LTI. This can either happen via an external activity tool (mod_lti) or as part of an embedding created by filter_opencast. In both ways the user is logged in at the opencast system as an LTI user. The user gets a temporary account, which matches the username in the moodle system. You can check the state of the logged in user in the opencast system by querying the address: YOUOPENCAST/info/me.json. Keep in mind that you might have multiple opencast servers if you separated your system, for instance, into admin and presentation node.
Initially, make sure that you configured LTI in the opencast system correctly (https://docs.opencast.org/r/8.x/admin/#modules/ltimodule/#configure-lti-optional) and that you provided the correct LTI credentials within moodle (either in filter_opencast or in the configuration of the external tool).
2. The temporary LTI user is given a set of roles by the opencast system. However, in order to function properly in combination with the moodle system, you also need to configure the moodleUserProvider (https://docs.opencast.org/r/8.x/admin/#configuration/security.user.moodle/). This user provider will give the students roles such as 42_Learner, which represents that the student is enrolled in the moodle course with the ID 42 with the role of a student.
3. The default configuration of the ACL settings of block_opencast ensures that each episode and series has ACL rules for the [COURSEID]_Learner and [COURSEID]_Instructor. In combination with the mentioned user provider the users of moodle get the correct roles so that they have read (and maybe write) privileges for the episodes and series.
