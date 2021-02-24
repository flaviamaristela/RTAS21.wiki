# Artifact Evaluation RTAS 2021
 

<table style="border-collapse: collapse; width: 100%; height: 85px;" border="1">
<tbody>
<tr style="height: 34px;">
<td style="width: 66.6666%; height: 34px; text-align: center;" colspan="2"><strong>EDF-LQ and EDF-GQ main specifications</strong></td>
</tr>
<tr style="height: 17px;">
<td style="width: 20.5219%; height: 17px;">EDF-LQ description</td>
<td style="width: 46.1447%; height: 17px;">Implementation of partitioned EDF with local queue for soft aperiodic tasks. Partititoning for hard sporadic and soft aperiodic tasks is carried out off-line</td>
</tr>
<tr style="height: 17px;">
<td style="width: 20.5219%; height: 17px;">EDF-GQ description</td>
<td style="width: 46.1447%; height: 17px;">Implementation of partitioned EDF with global queue for soft aperiodic tasks. Partititoning for hard sporadic&nbsp; tasks is carried out off-line, while soft tasks are placed ina global queue.</td>
</tr>
<tr style="height: 17px;">
<td style="width: 20.5219%; height: 17px;">Input</td>
<td style="width: 46.1447%; height: 17px;">task set composed of both hard sporadic and soft aperiodic tasks</td>
</tr>
<tr>
<td style="width: 20.5219%;">Output</td>
<td style="width: 46.1447%;">deadline miss per job, average response time per job, average preemption per job, average migration per job</td>
</tr>
</tbody>
</table>

### Table of Contents

Artifact Package Content
Development Environment and System Requirements
Installation Guide
Input File
OutPut Files
Quick guide for generating main results
Artifact Package Content

The submitted artifact package content is composed of three main files:

EDF-LQ.py: corresponding to the implementation of EDF-LQ scheduling approach
EDF-GQ.py: corresponding to the implementation of EDF-GQ scheduling approach
taskset.py: input task set file


### Development Environment and System Requirements

The simulation procedure described in the paper Effectively Scheduling Hard and Soft Real-Time Tasks on Multiprocessors was carried out in Simso simulation tool, available in Simso Project home page. Simso is a simulation tool developed in python, and in our simulation set-up it was installed on Windows 10 machine. WIndows 8 was also considered in our initial experiments

The machine used in the paper simulations was an Intel core i7 architecture, with 16GB of RAM.

In order to reproduce our experimental setup, users must ensure the following pre-requisites.

Python 3.7: available at Python Project Home Page
Simso Simulation Tool: Source Code and Graphical User Interface
Developed scheduler source code: EDF-LQ, EDF-GQ
Instructions ( -- Microsoft Windows --)

### Installing Python
Download and install Python interpreter. Our tool was developed in Python 3.7, thus we suggest users adopt the same version;
Add python executable file to the "path environment variable" (see Figures 1 and 2);
Add Scripts folder to the "path environment variable".
some text	some text
Installing Simso
Download and install Simso simulation tool (source code and GUI);
use pip program (available in \Python\Python37\Scripts) to install simsogui package;
Command: pip install simsogui
Download the according wheel for PyQt4 available on https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyqt4
use pip to install the package for PyQt4
We installed PyQt4 in Python 3.7 running on a x64 processor.
Command: pip install PyQt4-4.11.4-cp37-cp37m-win amd64.whl

### Artifact Package Files

Script for generating task sets:
The script file we used can be divided into three main parts:

file header: contains the input parameters that will rule the task sets generation;
generation procedure: responsible for generating the task set parameters;
output file configuration: defines the output files that will be generated after simulation. These files contains the the output parameters we use to generate our graphs.
File header:

#file header
# number of hard sporadic tasks
nperiodic = 6
# number of soft aperiodic tasks
naperiodic = 6
# total utilization of hard sporadic tasks
up = 3.2
# total utilization of soft aperiodic tasks
ua = 0.2
# total number of task sets
nsets = 300
min = 1
max = 50
simulation_duration = 1500

In this example, we configure the output file to generate 300 task sets, with 6 hard sporadic tasks and 6 soft aperiodic tasks. The simulation is carried out during 2000 ms. min and max parameters represent, respectively, the minimum and maximum values used in the in the task's period generation proceudre.

In our simulation set-up, hard tasks were assumed to have 80% of total system utilization. Thus, for task sets with m=4 processors, the utilization of hard sporadic tasks were set to be up=3.2.

As for the utilization of soft tasks, they were defined according to to four main ranges, as described in the paper. In this case, the output task sets are configured to have total utilization of 25% of the available slack, which is  ua=0.2.

 

File generation procedure:

uperiodic = task_generator.UUniFastDiscard(nperiodic, up, nsets)

tperiodic = task_generator.gen_periods_loguniform(nperiodic, nsets, min, max, round_to_int=True)

uperiodic is an array which stores the utilization of each periodic task according to UUNiFastDiscard procedure, implementd in Simso.

tperiodic is another array which contains the period of each hard sporadic task. As shown in the command line, such periods are generated according to a loguniform distribution, bounded within min and max values.

 

Output file configuration:

This section of the file is reponsible for organizing the output file. Bellow, a short illustrative example. 

arq.write("\n\n" + 8 * x + "#  Add a processor:")
arq.write("\n" + 8 * x + "configuration.add_processor(name=\"CPU 1\", identifier=1)")
arq.write("\n" + 8 * x + "configuration.add_processor(name=\"CPU 2\", identifier=2)")
arq.write("\n" + 8 * x + "configuration.add_processor(name=\"CPU 3\", identifier=3)")
arq.write("\n" + 8 * x + "configuration.add_processor(name=\"CPU 4\", identifier=4)")

arq.write("\n\n" + 8 * x + "# Add a scheduler:")
arq.write("\n" + 8 * x + "# configuration.scheduler_info.filename = \"C:\...\simso\schedulers\\EDF_LQ.py\"")
arq.write("\n" + 8 * x + "configuration.scheduler_info.clas = \"simso.schedulers.EDF_LQ\"")
For a more detailed version of this script, which highlights the sections that need to be edited, readers can consult input-taskset.html" file, which shows in red which parts of the file need to be edited so that the script run.

Input Task set File:

Using our artifact

After Python and Simso are properly installed, the next step is to prepare Simso to run EDF-LQ and EDF-GQ. TO do so, it is necessary to copy these schedulers to the simso schedulers folder.

Copy our scheduler files (EDF-LQ.py and EDF-GQ.py) into Simso scheduler folder: simso\schedulers
Our package contains an input task set. However, we also include an script in Python we used to generate our simulation task sets according to our needs. This file is described bellow:

Use the Microsoft Windows terminal to run the script: python taskset.py# 
