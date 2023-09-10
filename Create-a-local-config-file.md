A config file is a file named `.research_config` residing in the home directory of a computer that contains computer-specific paths to directories. Your config file may have one of the following two forms.

# Option 1 (more concise, but only compatible with Mac)

If you have a Mac computer, then your config file can be a bash script. Below is an example:
```
# local and remote paths to top-level data directories
LOCAL_INTERNAL_DATA_DIR="/Users/ekatsevi/data/projects/"
LOCAL_EXTERNAL_DATA_DIR="/Users/ekatsevi/data/external/"
REMOTE_INTERNAL_DATA_DIR="ekatsevi@hpcc.wharton.upenn.edu:~/data/projects/"
REMOTE_EXTERNAL_DATA_DIR="ekatsevi@hpcc.wharton.upenn.edu:~/data/external/"

# local paths to project-specific data directories
LOCAL_SCEPTRE_DATA_DIR=$LOCAL_INTERNAL_DATA_DIR"sceptre/"
LOCAL_SCEPTRE2_DATA_DIR=$LOCAL_INTERNAL_DATA_DIR"sceptre2/"

# local paths to external paper-specific data directories
LOCAL_GASPERINI_2019_DATA_DIR=$LOCAL_EXTERNAL_DATA_DIR"gasperini-2019/"
LOCAL_XIE_2019_DATA_DIR=$LOCAL_EXTERNAL_DATA_DIR"xie-2019/"

# remote paths to project-specific data directories
REMOTE_SCEPTRE_DATA_DIR=$REMOTE_INTERNAL_DATA_DIR"sceptre/"
REMOTE_SCEPTRE2_DATA_DIR=$REMOTE_INTERNAL_DATA_DIR"sceptre2/"

# remote paths to external paper-specific data directories
REMOTE_GASPERINI_2019_DATA_DIR=$REMOTE_EXTERNAL_DATA_DIR"gasperini-2019/"
REMOTE_XIE_2019_DATA_DIR=$REMOTE_EXTERNAL_DATA_DIR"xie-2019/"

# code directories
LOCAL_CODE_DIR="/Users/ekatsevi/code/research/"
LOCAL_SCEPTRE_CODE_DIR=$LOCAL_CODE_DIR"sceptre/"
LOCAL_SCEPTRE2_CODE_DIR=$LOCAL_CODE_DIR"sceptre2/"
```

# Option 2 (less concise, but compatible with all computers)

Regardless of your computer, your local config file can be an 
```
# local paths to project-specific data directories
LOCAL_SCEPTRE_DATA_DIR="/Users/ekatsevi/data/projects/sceptre/"
LOCAL_SCEPTRE2_DATA_DIR="/Users/ekatsevi/data/projects/sceptre2/"

# local paths to external paper-specific data directories
LOCAL_GASPERINI_2019_DATA_DIR="/Users/ekatsevi/data/external/gasperini-2019/"
LOCAL_XIE_2019_DATA_DIR="/Users/ekatsevi/data/external/xie-2019/"

# remote paths to project-specific data directories
REMOTE_SCEPTRE_DATA_DIR="ekatsevi@hpcc.wharton.upenn.edu:~/data/projects/sceptre/"
REMOTE_SCEPTRE2_DATA_DIR="ekatsevi@hpcc.wharton.upenn.edu:~/data/projects/sceptre2/"

# remote paths to external paper-specific data directories
REMOTE_GASPERINI_2019_DATA_DIR="ekatsevi@hpcc.wharton.upenn.edu:~/data/external/gasperini-2019/"
REMOTE_XIE_2019_DATA_DIR="ekatsevi@hpcc.wharton.upenn.edu:~/data/external/xie-2019/"

# code directories
LOCAL_SCEPTRE_CODE_DIR="/Users/ekatsevi/code/research/sceptre/"
LOCAL_SCEPTRE2_CODE_DIR="/Users/ekatsevi/code/research/sceptre2/"
```



