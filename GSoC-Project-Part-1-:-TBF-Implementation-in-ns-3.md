# Week 1 : 

1. Went through the Linux Source Code for TBF : http://elixir.free-electrons.com/linux/latest/source/net/sched/sch_tbf.c 
2. Cloned the ns-3-dev-git repo and created a TBF branch.
3. Created "ns-3-dev-git/src/traffic-control/model/tbf-queue-disc.h" :
    * Designed the TbfQueueDisc Class with the following parameters :
        
            `/*parameters for the TBF Queue Disc*/
             QueueDiscMode m_mode;     //!< Mode (Bytes or packets) 
             uint32_t m_limit;    //!< Maximum number of packets/bytes that can be stored
             int64_t m_burst;     //!< Size of the first bucket, in number of bytes/byte rate (expressed as maximum time needed to fill up the first bucket).
             DataRate m_rate;     //!< Speed at which tokens enter the first bucket.
             DataRate m_peakrate; //!< Speed at which tokens enter the second bucket (smaller one).
             int64_t m_mtu;       //!< Size of second bucket in number of bytes/byte rate (expressed as maximum time needed to fill up the second bucket).`

    * Designed the TbfQueueDisc Class with the following variables :
        
            `/*variables stored by TBF Queue Disc*/
             int64_t m_btokens;   //!< Current number of tokens in first bucket.
             int64_t m_ptokens;   //!< Current number of tokens in second bucket.
             //BurstStateT m_burstState;                     //!< Used to determine the current state of burst
             Time m_timeCheckPoint; //!< Time check-point`

    * Designed the TbfQueueDisc Class with the following main functions :
        
            `virtual bool DoEnqueue (Ptr<QueueDiscItem> item);
             virtual Ptr<QueueDiscItem> DoDequeue (void);
             virtual Ptr<const QueueDiscItem> DoPeek (void) const;
             virtual bool CheckConfig (void);
             virtual void InitializeParams (void);
             virtual void DoDispose (void);`

    * Designed the TbfQueueDisc Class with the following side functions to set and get the parameters:
        
            `void SetMode (QueueDiscMode mode);
             QueueDiscMode GetMode (void);
             void SetQueueLimit (uint32_t lim);
             void SetBurst (int64_t burst);
             int64_t GetBurst (void);
             void SetRate (DataRate rate);
             DataRate GetRate (void);
             void SetPeakrate (DataRate peakrate);
             DataRate GetPeakrate (void);`

4. Created ns-3-dev-git/src/traffic-control/model/tbf-queue-disc.cc : 
    * Added Attributes for those declared parameters.
    * Defined the declared functions in the TbfQueueDisc except DoDequeue().
    * Initialized the variables and assigned the size of the second bucket to the mtu of the NetDevice.
    * Changed the datatype of the m_rate and m_peakrate parameters to DataRate from uint64_t.
    * Fixed other comments from mentor during the weekly discussion.

5. Added these scripts to ns-3-dev-git/src/traffic-control/wscript

6. Compiled and Pushed to the TBF branch.

# Week 2 : 

1. Defined the DoDequeue() Functionality : 
    * Went through the DoDequeue Function in Linux which is kind of complex and realized that the number of tokens accumulated over time (m_btokens and m_ptokens) is measured in time quantity and that the size of buckets is expressed as depth/rate. 
    * Ported the rough understanding of the code with still some loose ends to clear up and verify.
2. Changed the DoEnqueue() function to remove the unnecessary checks that were already done by the internal queue.
3. Added the "peakrate > rate" and "burst > mtu" checks in the CheckConfig() Function.
4. Explored the need for a watchdog timer/scheduler and possibility for adding a different type of internal queue like RED or CODEL in TBF.
5. Ran the ns-3-dev-git/examples/traffic-control/traffic-control.cc example by using TbfQueueDisc as the root Queue Disc to see if it is properly installed and configured.

# Week 3 : 

1. Went through the code written so far with mentor. Superficially looks fine, but need to dig in deeper for conformance.
2. Completed the DoDequeue() Function : 
    * Watchdog Timer setup using Scheduler API in ns3 : Had some confusions regarding the watchdog timer that had to be designed to awaken the queue when there were enough tokens in the bucket for the blocked packet to be transmitted. But finally completed it by saving the EventId of the Scheduler API in DoDequeue().
    * Maintained the m_burst variable as the size of first bucket in bytes and whenever required was divided by the m_rate to get the time required to fill the first bucket.
    * Hence introduced the timeToFillFirstBucket and timeToFillSecondBucket variables in DoDequeue().
3. Finished the tbf.h and tbf.cc files. 
4. Started with ns-3-dev-git/examples/traffic-control/tbf-example.cc : 
    * Ported it from ns-3-dev-git/examples/traffic-control/traffic-control.cc.
    * Added tracing of m_btokens and m_ptokens.
    * Almost done with the example - need final approval from mentor.
    * Using the example to do a basic functionality testing of TBF - TBF seems to work fine, but need to do further testing. So far verified the following.
        * Data Rate = Token Rate = 1Mbps, Size of First Bucket = 125KB, - packets are dequeued smoothly without delay.
        * Data Rate (1Mbps) < Token Rate (1.2Mbps), Size of First Bucket = 150KB, - packets dequeued faster with little bursts since peak rate is not set.
        * Data Rate (1Mbps) > Token Rate (0.8Mbps), Size of First Bucket = 100KB, - packets are transmitted , but sometimes some packets get blocked and go into the queue waking scheduler condition. 
5. Figured out the correct default parameter values using Linux TBF man page.

# Week 4 : 

