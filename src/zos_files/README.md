z/OS Files Package
==================

Contains APIs to interact with files and data sets on z/OS (using z/OSMF files REST endpoints).

Examples
------------

<strong>Create a dataset</strong>  

```
from zowe.core_for_zowe_sdk import ProfileManager
from zowe.zos_files_for_zowe_sdk import DatasetOption, Files

profile = ProfileManager().load(profile_name="zosmf")
files_info = Files(profile)

files_info.ds.create("DATASETNAME", options=DatasetOption(
    primary=10,
    secondary=1,
    alcunit="TRK",
    lrecl=80
))
```

<strong>Read the content of a dataset</strong>  

```
from zowe.core_for_zowe_sdk import ProfileManager
from zowe.zos_files_for_zowe_sdk import Files

profile = ProfileManager().load(profile_name="zosmf")

with Files(profile) as files_info:
    print(files_info.ds.retrieve_content("ZOWEUSER.PUBLIC.MY.DATASET.JCL(MEMBER)"))
```

<strong>Delete a dataset member</strong>  

```
from zowe.core_for_zowe_sdk import ProfileManager
from zowe.zos_files_for_zowe_sdk import Files

profile = ProfileManager().load(profile_name="zosmf")

with Files(profile) as files_info:
    files_info.ds.delete(dataset_name="ZOWEUSER.PUBLIC.MY.DATASET.JCL", member_name="MEMBER")
```
