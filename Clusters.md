# How to submit jobs with limbo on clusters?

OAR (oarsub) and Torque (qsub) are supported. The system is very similar to the system used in [http://github.com/sferes2/sferes2](Sferes2), therefore if you know Sferes2, it will be easy for you.

Depending on the scheduler, we have to commands:
- `./waf --qsub=your_json_file.json`
- `./waf --oar=your_json_file.json`

The json file should look like this (for both OAR or Torque):

    {
     "exps" : ["hexa_duty_text"],
     "bin_dir" : "/nfs/hal01/jmouret/git/sferes2/build/default/exp/hexa_duty_cycle",
     "res_dir" : "/nfs/hal01/jmouret/data/maps_hexapod-slippy/",
     "email" : "JBM",
     "wall_time" : "270:00:00",
     "nb_runs" : 2,
     "nb_cores" : 24,
    }

Explanations:
- exps is the list of the experiments; these are binary names that will be found in bin_dir; this is an array: you can have as many binary names as you want (separate with a comma)
- res_dir is where to store the results. Limbo will create a directory for each experiments. For instance, here is the directory structure for this json:

    data/
     +-- hexa_duty_text/
     +--+--- exp_0/
        +--- exp_1/

- email could be your e-mail (to receive an e-mail when the job is finished). It is currently not supported for OAR
- wall_time is the number of hours for your job (be careful that your job will be killed at the end of this time; however, if you put a number to high, your job will be redirected to low-priority queues)
- nb_runs is the number of replicates of each experiment
- nb_cores is the number of cores for a single experiment (MPI is currently not supported in limbo)
- bin_dir is the directory where we should expect the binaries that correspond to the experiments; be careful that the directory needs to be accessed from all the nodes (typically, it should be on NFS)





    
 