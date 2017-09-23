Here is a very simple Rmpi example to print "Hello World."

## Run

On the scompile node, submit a batch file onto the job queue first. Batch file is [here](../blob/master/example/hello_world/Hello.batch).

    sbatch hello.batch

then we can see the following message in output file.

    Lmod is automatically replacing "intel/16.0.3" with "gcc/6.1.0"

    Activating Modules:
      1) openmpi/2.0.1

    Hello world from process 000 of 004, on host shas0612
    Hello world from process 003 of 004, on host shas0621
    Hello world from process 002 of 004, on host shas0618
    Hello world from process 001 of 004, on host shas0617
    [1] 1
    [1] 1
    [1] 1
    [1] 1
    [1] 1
    [1] 1
    [1] 1
    [1] 1



