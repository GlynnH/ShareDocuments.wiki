SELECT job_id,task_index,begin_time,end_time,task_name,current_run_type,execution_status,listener_num FROM `taskmgr_task` 
WHERE job_id=(SELECT job_id FROM taskmgr_job 
where job_def_name LIKE '%rdsCreate%' AND request LIKE CONCAT('%',(SELECT id FROM rds_instance 
where name='%DWS_LV-dws-cn-cn-1-1%' and clusterId  ='a5b2bf3e-94b8-4f92-b140-03fd70c59986' ),'%'));

8HD5agiwfJrx0ptc@ECS

SELECT job_id,task_index,begin_time,end_time,task_name,current_run_type,execution_status,listener_num FROM `taskmgr_task` 
WHERE job_id=(SELECT job_id FROM taskmgr_job 
where job_def_name LIKE '%rdsCreate%' AND request LIKE CONCAT('%',(SELECT id FROM rds_instance 
where name like '%dws-largenode-test-dws-cn-cn-1-1%' ),'%'));
SELECT job_id,task_index,begin_time,end_time,task_name,current_run_type,execution_status,listener_num FROM `taskmgr_task` 
WHERE job_id=(SELECT job_id FROM taskmgr_job 
where job_def_name LIKE '%rdsCreate%' AND request LIKE CONCAT('%',(SELECT id FROM rds_instance 
where name like '%dws-largenode-test-dws-cn-cn-2-1%' ),'%'));
SELECT job_id,task_index,begin_time,end_time,task_name,current_run_type,execution_status,listener_num FROM `taskmgr_task` 
WHERE job_id=(SELECT job_id FROM taskmgr_job 
where job_def_name LIKE '%rdsCreate%' AND request LIKE CONCAT('%',(SELECT id FROM rds_instance 
where name like '%dws-largenode-test-dws-dn-1-1%' ),'%'));


select task.* from taskmgr_task as task left outer join taskmgr_job as job on job.job_id = task.job_id where job.request like '%6f9033f1-c4ee-48a0-bd32-148ea486e3b7%' order by job_id, task_index asc;

select job_id,t.server_hostname,execution_status,job_def_name,fail_reason,begin_time,end_time from taskmgr_job t where request like '%6f9033f1-c4ee-48a0-bd32-148ea486e3b7%' ORDER BY end_time desc;

SELECT job_id,task_index,begin_time,end_time,task_name,current_run_type,execution_status,listener_num FROM `taskmgr_task` 
WHERE job_id=(SELECT job_id FROM taskmgr_job 
where job_def_name LIKE '%rdsCreate%' AND request LIKE CONCAT('%',(SELECT id FROM rds_instance 
where name like '%es-test-ess-esn-1-1%' ),'%'));