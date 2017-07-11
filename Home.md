# This is a wiki for Internship project on CHOKe

## Weekly progress

### Week 1 (May 29 - June 5, 2017)

- Created a github repository for this project.
- Read the paper "CHOKe A Stateless Active Queue Management Scheme for approximating fair bandwidth allocation."
- Referred to Linux code of CHOKe.
- Started coding choke-queue-disc.cc and choke-queue-disc.h 
- Added packet filter for classifying flows

### Week 2 (June 6 - June 15, 2017)

- Looking into how to drop a packet from the queue at a random position. Checking whether to implement a new queue with this functionality or to add a method in drop-tail-queue.

### Week 3 (June 16 - June 29, 2017)

- Added a new queue drop-random-queue with functions PeekRandom() and RemoveRandom()
- Modified choke-queue-disc to use drop-random-queue

### Week 4 (June 30 - July 11, 2017)

- Edited ipv4-packet-filter and ipv6-packet-filter to remove choke-packet-filter. Existing fq-codel-packet-filter is used for classifying as it performs the same function as choke-packet-filter.
- Modified drop-random-queue to remove PeekRandom() and add EnqueueRandom().
- Added choke-queue-disc-test-suite.
