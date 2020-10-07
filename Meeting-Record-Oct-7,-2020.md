- Title: Smart Vehicle Scheduling for Shared Riding Service

- Do they use SUMO for vehicle mobility simulation? Check GeoPrune paper reference [17, 27]
> Not specified.

[17] http://www.vldb.org/pvldb/vol7/p2017-huang.pdf 
> The simulation framework is implemented in C++. We run the experiments on cluster nodes with an Intel Xeon X5550 (2.67GHz) processor. The simulation implementation is single-threaded, and memory usage is limited to three gigabytes.

[27] http://www.vldb.org/pvldb/vol11/p1633-tong.pdf
> GeoPrune used the same datasets as this paper. All the algorithms are implemented in GNU C++. The experiments are conducted on a server with 40 Intel(R) Xeon(R) E5 2.30GHz processors with hyper-threading enabled and 128GB memory. The simulation implementation is single-threaded, and the total running time is limited to 10/20 hours for Chengdu and NYC. 

- What is our problem?
 . Problem Formulation: Formulate our problem
   * Objective
   * Assumptions
   * Our System Architecture on a road network
> > > DSRC, 5G - can think about it
> > > We can think of building two versions. First version can be simple e.g., with fixed 10 bus stops. It can be generalized in the second version.
   * Overall Idea of our scheme
 . Example Paper: SAINT
   http://iotlab.skku.edu/publications/international-journal/SAINT-TVT-2016.pdf
 
- For performance evaluation,
  . What **parameters** should be considered?
> > - Number of vehicles
> > - Number of passengers (or arrival rates)
> > - Number of source and destination places
> > - Background traffic (e.g., rush hours and road accidents for congestion)

  . What **metrics** should be considered?
    - Quality of Service (QoS): The detour ratio (e.g., 0.5 = 50%)

- Reference Paper for Problem Formulation and Slides: TSF
 . http://iotlab.skku.edu/publications/international-conference/TSF-ICDCS10.pdf
 . http://iotlab.skku.edu/data/ICDCS-2010-TSF-Presentation.pptx

### Side Note.

Parameters x-axis
Metrics y-axis

Dropbox will be shared so that I can upload and manage research papers.

Refer to the slides above and prepare for the next meeting; probably use animations

