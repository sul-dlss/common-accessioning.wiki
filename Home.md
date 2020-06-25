Welcome to the common-accessioning wiki!

# Find Runaway Jobs

This is code we used find jobs that were proliferating (they were all related to the desc-md step in the accessionWF)

```ruby
druids = []
problematic_druids = []
Resque.redis.lrange("queue:accessionWF_default",0,-1).each do |job|
  job = Resque::Job.decode(job)
  druid = job['args'].first
  job_class = job['class']
  next unless job_class == "Robots::DorRepo::Accession::DescriptiveMetadata"
  problematic_druids << druid if druids.include?(druid)
  druids << druid
end
```