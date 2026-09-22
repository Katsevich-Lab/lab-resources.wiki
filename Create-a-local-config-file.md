A config file is a file named `.research_config` in your home directory containing paths to data and code. Your laptop's file should use paths for **your** machine and PennKey. On Betty, link to the lab's shared `research_config` as described in [Getting Started](https://github.com/Katsevich-Lab/lab-resources/wiki/Getting-Started#set-up-parcc-betty); do not use the laptop example there.

# Option 1 (concise, for a Bash-compatible shell)

If you use a Bash-compatible shell, your laptop config can derive project paths from top-level paths. Replace `<PennKey>` and the local paths below with your own values:
```
# local and remote paths to top-level data directories
LOCAL_INTERNAL_DATA_DIR="/Users/ekatsevi/data/projects/"
LOCAL_EXTERNAL_DATA_DIR="/Users/ekatsevi/data/external/"
REMOTE_INTERNAL_DATA_DIR="<PennKey>@login.betty.parcc.upenn.edu:/vast/projects/ekatsevi/wharton/data/projects/"
REMOTE_EXTERNAL_DATA_DIR="<PennKey>@login.betty.parcc.upenn.edu:/vast/projects/ekatsevi/wharton/data/external/"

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

# Option 2 (explicit paths)

Alternatively, list each path explicitly. Replace `<PennKey>` and the local paths with your own values:
```
# local paths to project-specific data directories
LOCAL_SCEPTRE_DATA_DIR="/Users/ekatsevi/data/projects/sceptre/"
LOCAL_SCEPTRE2_DATA_DIR="/Users/ekatsevi/data/projects/sceptre2/"

# local paths to external paper-specific data directories
LOCAL_GASPERINI_2019_DATA_DIR="/Users/ekatsevi/data/external/gasperini-2019/"
LOCAL_XIE_2019_DATA_DIR="/Users/ekatsevi/data/external/xie-2019/"

# remote paths to project-specific data directories
REMOTE_SCEPTRE_DATA_DIR="<PennKey>@login.betty.parcc.upenn.edu:/vast/projects/ekatsevi/wharton/data/projects/sceptre/"
REMOTE_SCEPTRE2_DATA_DIR="<PennKey>@login.betty.parcc.upenn.edu:/vast/projects/ekatsevi/wharton/data/projects/sceptre2/"

# remote paths to external paper-specific data directories
REMOTE_GASPERINI_2019_DATA_DIR="<PennKey>@login.betty.parcc.upenn.edu:/vast/projects/ekatsevi/wharton/data/external/gasperini-2019/"
REMOTE_XIE_2019_DATA_DIR="<PennKey>@login.betty.parcc.upenn.edu:/vast/projects/ekatsevi/wharton/data/external/xie-2019/"

# code directories
LOCAL_SCEPTRE_CODE_DIR="/Users/ekatsevi/code/research/sceptre/"
LOCAL_SCEPTRE2_CODE_DIR="/Users/ekatsevi/code/research/sceptre2/"
```


