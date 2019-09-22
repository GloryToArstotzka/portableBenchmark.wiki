# How to use the program as a regular user:

* after you open the program you can press P to start a benchmark
* if you have any error or crash , open the program using start_pB.bat
* a benchmark lasts about 12 seconds and you have a sound effect when it ends
* DO NOT ALT-TAB during benchmark , because the game uses resources only when focused
* DO NOT have any form of video or game open while benchmarking , because pB monitors GPU usage as a whole , not per process
* benchmarks can be found in "benchmarks/"
* when a benchmark is finished , the word "finished" is added at the end of that folder.
* ONLY nvidia GPUs were tested with this program , if you have an AMD gpu and you are willing to help test. tell me on discord
* pB has been tested ONLY on windows




# How to use the program as a developer:

* first of all , all the rules above apply here too
* the mainly libraries used for this program were : psutil, GPUtil and win32api
  * **psutil** was used for CPU, RAM usages
  * **GPUtil** was used for GPU usages
  * **win32api** was used to focus e_hunt for the benchmark
* benchmarks have an advanced results folder. infomation there is organised like this
  * each sample starts with this order "**CPU STATS**, **GPU STATS**, **MEMORY STATS**"
    * **CPU stats** is made by 4 small categories : "**CPU_USAGE**, **IO_counters**, **num_threads**, **num_handles**"
      * **CPU_USAGE** is found using `round(e_hunt.cpu_percent(interval=0.75)/psutil.cpu_count(), 4)`
        * **e_hunt** its the game process. for more information about the process object . here are docs : https://psutil.readthedocs.io/en/latest/#process-class
        * round function is a built-in python function which rounds the result
        * for more information about `process.cpu_percent(interval)`  : https://psutil.readthedocs.io/en/latest/#psutil.Process.cpu_percent
      * **IO_counters** is found using `e_hunt.io_counters()`
   	    * I have no idea what is this, but it looked important , docs : https://psutil.readthedocs.io/en/latest/#psutil.Process.io_counters
      * **num_threads** is found usng `e_hunt.num_threads()`
        * docs : https://psutil.readthedocs.io/en/latest/#psutil.Process.num_threads
      * **num_handles** is found using `e_hunt.num_handles()`
   	    * docs : https://psutil.readthedocs.io/en/latest/#psutil.Process.num_handles
   	* **GPU stats** is made by **GPU_lOAD** and **GPU_MEMORY_USED**
   	  * **GPU_lOAD** is found using `round(gpu.load*100, 4)`
   	    * `gpu.load` docs can be found here https://github.com/anderskm/gputil , under the "Helper functions" at "class GPU" and in properties
   	  * **GPU_MEMORY_USED** is found using `gpu.memoryUtil`
   	  	* gpu.memoryUtil can be found also on GPU class like gpu.load . https://github.com/anderskm/gputil
   	* **RAM stats** is made by **OVERALL_SYSTEM_RAM_USAGE** and **RAM_Dump_E_Hunt**
   	  * **OVERALL_SYSTEM_RAM_USAGE** is found using `psutil.virtual.memory()` https://psutil.readthedocs.io/en/latest/#memory
   	  * **RAM_Dump_E_Hunt** is found using `e_hunt.memory_info()` https://psutil.readthedocs.io/en/latest/#psutil.Process.memory_info

* keep in mind that the benchmark files are written AFTER all samples were gathered
* if more informations are needed such as "how the program was packaged" or "how did you check for keyboard input", I'll answer that, if requested, in the next update