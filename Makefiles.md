***
The **module** package allows users to access non-standard tools or alternate versions of standard packages. This is used in _Makefiles_ to configure tools needed in a design as specific modules can be loaded, unloaded, etc. Example of these modules are Xilinx packages with different versions (each version is a different package). Shown below is a list of commands that you could run in your in your system:

<pre> module list                -- Lists currently loaded modules  </pre> 
<pre> module avail               -- Lists available packages  </pre> 
<pre> module spider              -- Lists available packages in a different format   </pre> 
<pre> module help [modulefile]   -- Provides description of specified module   </pre> 
<pre> module show [modulefile]   -- Displays info about specified module, including environment changes, dependencies, software version and path </pre> 
<pre> module load [modulefile]   -- Loads module or specifies which dependencies have not been loaded   </pre> 
<pre> module unload [modulefile] -- Unloads specified module from environment   </pre> 
<pre> module purge               -- Unloads all loaded modules   </pre> 

***
