This is one way of running MUSIC on OpenScience Grid (OSG), using prebuilt OSG Singularity containers

# How it works

The idea is to tell HTCondor (the scheduler on OSG) to load a prebuilt Singularity container on the compute node, such that the node effectively becomes a virtual machine. This provides a consistent and uniform access to libraries across different nodes.

Example for "submit" script
```
#!/bin/bash

#
universe = vanilla

# Make sure the compute node has Singularity
requirements = HAS_SINGULARITY == TRUE && OSG_HOST_KERNEL_VERSION >= 31000
# Load this Singularity image on the node
+SingularityImage = "/cvmfs/singularity.opensciencegrid.org/opensciencegrid/osgvo-ubuntu-20.04:latest"

# Within the "virtual machine" resulting from loading the prebuilt Singularity container, one can run anything. Here, it will run "run.sh"...
executable = run.sh
#... with the following arguments
arguments = $(event_id) $(design_id)

# Files to transfer to the virtual machine
# Note that we need to have prebuilt MUSIC on this virtual machine (inconvenient, but only need to do it once)
transfer_input_files = .../compiled_for_osgvo-ubuntu-20.04/MUSIChydro, .../compiled_for_osgvo-ubuntu-20.04/libmusic.so, .../music_initial_condition$(event_id).txt, .../eos.zip
transfer_output_files = outputs.zip
transfer_output_remaps = " outputs.zip = results/design_$(design_id)/$(event_id)/outputs.zip "

error = logs/job.$(Cluster).design_$(design_id).$(event_id).error
output = logs/job.$(Cluster).design_$(design_id).$(event_id).output
log = logs/job.$(Cluster).design_$(design_id).$(event_id).log

#
request_cpus = 1
request_memory = 2 GB
request_disk = 3 GB

# We can loop over multiple parameters, effectively submitting multiple jobs
queue event_id, design_id  from task_list.txt
```

The file "run.sh" might look like
```
#!/bin/bash
printf "Start time: "; /bin/date
printf "Job is running on node: "; /bin/hostname
printf "Job running as user: "; /usr/bin/id
printf "Job is running in directory: "; /bin/pwd

export LD_LIBRARY_PATH=$PWD:$LD_LIBRARY_PATH

unzip eos.zip

music_input_name="music_initial_condition${event_id}.txt"

time ./MUSIChydro $music_input_name

cat surface_eps* > surface.dat

sed -i -e 's/mode 2/mode 3/g' $music_input_name

time ./MUSIChydro $music_input_name

zip -9 -r outputs.zip outputs/*

```



# The OSG Singularity containers

They can be found here:
https://support.opensciencegrid.org/support/solutions/articles/12000073449


# How to compile the code on the OSG Singularity container

One can run the Singularity container on the login node to compile the code [see https://support.opensciencegrid.org/support/solutions/articles/12000024676-use-containers-on-the-osg#exploring-images-on-the-submit-host]
```
singularity shell \
            --home $PWD:/srv \
            --pwd /srv \
            --bind /cvmfs \
            --scratch /var/tmp \
            --scratch /tmp \
            --contain --ipc --pid \
            /cvmfs/singularity.opensciencegrid.org/opensciencegrid/osgvo-ubuntu-20.04:latest


# Create a temporary tmp directory, since the default one may not have enough diskspace for compilation
mkdir tmp_tmp
export TMPDIR=`readlink -f tmp_tmp`

git clone https://github.com/MUSIC-fluid/MUSIC.git music
cd music
mkdir build
cd build
cmake ..
make -Bj
make install
```

This will create executables that can run on the specified OSG Singularity container.

Another option is to use the "submit" script described in the previous sections. In that case, the "run.sh" script should only compile the code and copy it out.

# Why not compile the code every time on the OSG Singularity container?

First, because it can be slow. Second, compilation might not work on every node, because CMake might use the /tmp/ directory, and this directory may not be available on every node (though I'm sure there are workarounds).