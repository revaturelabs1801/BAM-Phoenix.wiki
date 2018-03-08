`Current Monolith Dependencies:
AssignForceSyncController -> AssignForceSyncService
BatchController ->  BatchService BamUserService
CalendarController -> SubtopicService TopicService 
CirriculumController -> CurriculumService CurriculumSubtopicService SubtopicService
SubTopicController -> TopicService SubtopicService
SubtopicAddController -> SubtopicService
TopicController -> TopicService
UserController -> BamUserService BatchService 
AssignForceSyncService -> BatchService BamUserService
BamUserDetailService -> BamUserService BamUserRepository // for security; not used yet?
BamUserService -> BamUserRepository BatchRepository EmailRun
BatchService -> BatchRepository BatchTypeRepository
CurriculumService -> CurriculumRepository CurriculumSubtopicRepository 
CurriculumSubtopicService -> CurriculumSubtopicRepository 
EmailRun -> MailService
MailService
PasswordGenerator
SubtopicService -> SubtopicRepository BatchRepository SubtopicNameRepository SubtopicStatusRepository SubtopicTypeRepository 
TimedSyncService
TopicService -> TopicWeekRepository TopicNameRepository 
Endpoints and the Services they use:
AssignForceSyncController
/refreshbatches -> AssignForceSyncService
BatchController(/batches)
/all -> BatchService
/past/email -> BatchService BamUserService
/future/email -> BatchService BamUserService
/inprogress/email -> BatchService BamUserService
/allinprogress/email -> BatchService BamUserService
/byId/batchId -> BatchService
/updatebatch -> BatchService
/batchtypes -> BatchService
CalendarController(/calendar)
/subtopicspagination/batchId/pageNumber/pageSize -> SubtopicService 
/subtopics/batchId -> SubtopicService
/getnumberofsubtopics/batchId -> SubtopicService
/topics/batchId -> TopicService
/dateupdate/subtopicId/batchId/date -> SubtopicService
/statusupdate/subtopicId/batchId/status -> SubtopicService
/addtopics -> TopicService
CirriculumController(/cirriculum)
/all -> CirriculumService
/getcurriculum/cId -> CirriculumService
/schedule/cId -> CirriculumService CirriculumSubtopicService
/topicpool -> SubtopicService
/subtopicpool -> SubtopicService
/addcurriculum -> CirriculumService CirriculumSubtopicService
/makemaster/cId -> CirriculumService
/syncbatch/id -> CurriculumService CurriculumSubtopicService SubtopicService
/deleteversion -> CirriculumService
SubTopicController(/subtopic)
/updatestatus -> SubtopicService
/add/typeId/topicId/subtopicName -> TopicService SubtopicService
/remove/subtopicId -> SubtopicService
/ispopulated/batchId -> SubtopicService
/removebybatch/batchId -> SubtopicService
SubtopicAddController(/subtopic)
/addsubtopic -> SubtopicService
TopicController(/topic)
/add/newTopicName -> TopicService
UserController(/users)
/all -> BamUserService
/alltrainers -> BamUserService
/allassociates -> BamUserService
/inbatch/batchId -> BamUserService
/drop/userId -> BamUserService
/update -> BamUserService
/register -> BamUserService
/reset -> BamUserService
/remove/userId -> BamUserService
/add/userId/batchId -> BamUserService BatchService 
/notinabatch -> BamUserService
/recovery -> BamUserService`
