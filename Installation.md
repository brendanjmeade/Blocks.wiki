To get started:
---------------
1. Clone **[Blocks](https://github.com/brendanjmeade/Blocks)** from Github.
2. Run the following commands on the Matlab command prompt:
```matlab
blockshome = '~/MATLAB/Blocks');
cd(blockshome) % Edit path to where you placed the Blocks directory
cd BlocksUtilities
blockspath(blockshome) % This function adds the Blocks subdirectories to your Matlab path
```

3. You can create a new template model directory structure using:
```matlab
blocksdirs('~/MATLAB/Blocks/California')
% Edit path to specify your project name; a new directory will be created if it doesn't exist
```