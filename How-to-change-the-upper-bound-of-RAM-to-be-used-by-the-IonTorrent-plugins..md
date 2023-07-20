## Introduction

IonTorrent plugins are managed by the SGE queue *plugin.q* in the IonTorrent server.  By default, 48G memory was assigned, which means that the plugin jobs which hits the limit will be killed (with the exit code 143 usually).  

The plugin *TypeSeq2* requires lots of RAM to process the demultiplexing of 3`-barcode.  Therefore, we have increased the RAM limit to 80G, which is sufficient for most sequencing runs. However, it might be still necessary to change the RAM setting for some particular runs.  The process is simple, consisting of two steps:
1. Ssh access to the IonTorrent server.
2. Change the RAM setting of *plugin.q*.

## Methods
### 1. Ssh to the IonTorrent server 
```bash
ssh ionadmin@XXX.XXX.XXX.XXX

```

### 2. Change the RAM setting of *plugin.q*
#### 2A. List the current setting of plugin.q
```bash
qconf -sq plugin.q 
qname                 plugin.q
hostlist              TsVm
seq_no                0
load_thresholds       np_load_avg=75.0
suspend_thresholds    NONE
nsuspend              1
suspend_interval      00:05:00
priority              10
min_cpu_interval      00:05:00
processors            UNDEFINED
qtype                 BATCH INTERACTIVE
ckpt_list             NONE
pe_list               ion_pe
rerun                 FALSE
slots                 1,[TsVm=1]
tmpdir                /tmp
shell                 /bin/bash
prolog                /usr/share/ion-tsconfig/gridengine-scripts//plugin-prolog.sh
epilog                /usr/share/ion-tsconfig/gridengine-scripts//plugin-epilog.sh
shell_start_mode      posix_compliant
starter_method        NONE
suspend_method        NONE
resume_method         NONE
terminate_method      SIGTERM
notify                00:00:60
owner_list            NONE
user_lists            NONE
xuser_lists           NONE
subordinate_list      NONE
complex_values        NONE
projects              NONE
xprojects             NONE
calendar              NONE
initial_state         default
s_rt                  86400
h_rt                  86405
s_cpu                 INFINITY
h_cpu                 INFINITY
s_fsize               INFINITY
h_fsize               INFINITY
s_data                INFINITY
h_data                INFINITY
s_stack               8M
h_stack               INFINITY
s_core                INFINITY
h_core                INFINITY
s_rss                 INFINITY
h_rss                 INFINITY
s_vmem                480G
h_vmem                48G
```

#### 2B. Change the RAM limit to 100G
```bash
sudo qconf -mattr queue s_vmem 100G  plugin.q  -mattr queue h_vmem 100G  plugin.q
```

#### 2C. Repeat the step 2A again to confirm the change. 

:bookmark: Note that the default RAM setting for the *plugin.q* queue is 48G.  The assignment of higher RAM may reduce the concurrent jobs handled by IonTorrent servers. 
