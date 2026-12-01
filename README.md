# nebius-postgres-backup-terraform

This module now lives at
[omnistrate-oss/nebius-backup-bucket-terraform](https://github.com/omnistrate-oss/nebius-backup-bucket-terraform),
which holds the same history: every module commit of this repository, up to `b390201`, has the
same SHA there. New changes go to that repository. This repository stays available so that plans that pin its commits
keep working.

This Terraform module creates the Nebius Object Storage bucket and the credentials that the
Omnistrate Postgres (CloudNativePG) service on Nebius uses for backups. The Omnistrate plan runs
the module once per instance, and the CNPG Barman Cloud plugin archives WAL and base backups to
the bucket.

## Resources

For one instance, the module creates:

- a bucket named after the instance, with every object in the configured storage class;
- a writer service account, group and access key with `storage.editor` on the bucket only, used by
  Barman for WAL archiving and backups;
- a reader service account, group and access key with `storage.viewer` on the bucket only, used
  when another instance restores from this instance's backups.

Each group receives its role twice, and both grants are scoped to this bucket. The bucket policy
grants the role on the objects of the bucket. An access permit on the bucket grants the same role on
the bucket itself, which bucket-level calls such as `HeadBucket` need. Barman Cloud calls
`HeadBucket` before it archives WAL, and without the permit Nebius answers it with 403. Neither key
can list or reach other buckets.

## Inputs

| Name | Description |
| --- | --- |
| `instance_id` | Omnistrate instance ID. It names every resource of the module. |
| `name_suffix` | Suffix of the resource names, which are `<instance_id>-<name_suffix>` plus `-writer` or `-reader`. The default `pg-backup` keeps the names of existing Postgres and MySQL instances. The Kafka plan sets `kafka-ts` for its tiered storage bucket. |
| `region` | Nebius region of the deployment cell, for example `us-north1`. It selects the project, the storage class and the S3 endpoint. |
| `project_ids_by_region` | Map from region to the project that holds the buckets of that region. |
| `project_id` | Project to use when `project_ids_by_region` has no entry for `region`. |
| `storage_class_by_region` | Map from region to `STANDARD` or `ENHANCED_THROUGHPUT`. Use `ENHANCED_THROUGHPUT` in regions where the tenant has no `STANDARD` quota. |
| `storage_class` | Class to use when `storage_class_by_region` has no entry for `region`. The default is `ENHANCED_THROUGHPUT`. |

The module fails at plan time when neither `project_ids_by_region` nor `project_id` gives a project
for `region`.

## Outputs

`bucket_name`, `bucket_region`, `project_id`, `s3_endpoint` (`https://storage.<region>.nebius.cloud`),
`writer_access_key_id`, `writer_secret_access_key`, `reader_access_key_id` and
`reader_secret_access_key`. The secret keys are marked sensitive.

## Deleting

Nebius refuses to delete a bucket that still holds objects. The Omnistrate delete workflow empties
the bucket before Terraform destroys it.
