---
layout: project
title: "Compliant but Not Safe: The Boeing 737 MAX"
description: An ethical analysis of the 737 MAX crashes using the Luegenbiehl framework and the ASME Code of Ethics, from MAE 4300 Engineers in Society
technologies: [Luegenbiehl ethical decision framework, ASME Code of Ethics]
image: /assets/images/737-max-planform.jpg
imagealt: Underside of a Southwest Airlines Boeing 737-8 MAX departing Boston
---

This is my analysis of the Boeing 737 MAX crashes from MAE 4300, Engineers and Society, at Cornell. Over three weeks I posed ethical questions about the case and then worked through them using Luegenbiehl's ethical decision framework and the ASME Code of Ethics. This write-up pulls that work together and answers the questions I narrowed down to throughout the process.

##### Background

Two 737 MAX aircraft crashed less than five months apart: Lion Air Flight 610 in October 2018 and Ethiopian Airlines Flight 302 in March 2019, and 346 people died in total. In both of these crashes, MCAS, which is a flight control system meant to correct the MAX's tendency to pitch up, kept pushing the nose down because a single angle of attack (AOA) sensor was feeding it bad data.

On Lion Air 610, a replacement sensor installed the day before had a 21° error that nobody caught. The night before the crash, a different crew on the same airplane hit the same problem and recovered with manual trim, but their maintenance report left that fact out (KNKT, 2019).

On Flight 302, bad AOA data again triggered MCAS after takeoff, and Ethiopia's investigators concluded that its repeated nose-down trim was what made the airplane uncontrollable (EAIB, 2022). The MAX was grounded for about 20 months. The airplane had been certified under FAA rules. The gap between a certified airplane and a safe one is what this entire analysis is about.

##### Ethical Issues and Evidence

I started with 10 "Should..." questions about the case, from whether MCAS development should have been a black box to whether executive pay should be withheld after a crisis like this. I narrowed them down to the three I think drove most of the other questions. My scope is the engineering and organizational decisions that were made prior to the MAX entering service, rather than legal liability or how the crews performed.

1. **Should engineers who raise safety concerns be better protected?** A concern that gets dismissed never reaches the people who have the ability to act on it. In 2018, Ed Pierson, who was a senior manager at the Renton factory, asked to pause production over worker fatigue and quality issues that were arising and was turned down (Pierson, 2019). Boeing's board also had no committee responsible for airplane safety and no regular way for management to report safety concerns to the directors (Delaware Court of Chancery, 2021).
2. **Should executive pay be tied to schedule and new releases?** When speed is what gets rewarded, the corners get cut. Boeing aimed for Level B differences training, so pilots never had to practice an MCAS failure in a simulator (DOJ, 2021). Yet the 2020 fix had MCAS use both AOA sensors, which shows a safer design was available the entire time and not pursued (FAA, 2020).
3. **Should regulation be independent of the company being regulated?** Independent review is the check that confirms the system is actually ready to fly. The FAA, which relied on Boeing employees for much of the certification work, had limited awareness of MCAS (JATR, 2019). Boeing's safety assessment assumed pilots would quickly counter a faulty MCAS input, but the NTSB found that one bad sensor reading set off multiple alerts at once, which made things difficult (NTSB, 2019). Even during recertification in 2020, Senate investigators found that Boeing had inappropriately influenced FAA simulator tests of how pilots responded to an MCAS failure (Senate Commerce Committee, 2020).

##### Assumptions and Definitions

Some important facts aren't public, so I made three reasonable assumptions:

- The late expansion of MCAS to low speeds was treated as a minor flight test change and never went back through a full safety system review.
- A two-sensor design was passed over because a disagree alert could have meant more pilot training, costing the company money.
- Some employees kept concerns to themselves because the culture rewarded cost and schedule and didn't reliably protect the people that spoke up about issues.

I also defined three value-laden terms the way Boeing, victims' families, and the FAA would each use them, because the definition you pick decides where responsibility falls.

- **Safety:** For Boeing, a safe airplane was one that met FAA certification. For the families, it meant no design flaw could have the potential to hurt passengers. The FAA looks for an acceptably low probability of catastrophic failure. If safety just means certifiable, Boeing followed the rules. If it means removing known hazards, relying on one sensor makes Boeing responsible for the crisis.
- **Adequate pilot training:** Boeing wanted 737 NG pilots to move to the MAX with minimal extra training, and the FAA considers training adequate if it covers the differences that it approves. The families' view is that pilots have to be told about any automated system that can move the controls of the plane. Under Boeing's definition, the crew shares the blame for the failures. Under the families', leaving MCAS out of the manuals was the part that set pilots up for failure.
- **Oversight:** Boeing saw FAA-authorized Boeing engineers signing off on compliance as oversight, and the FAA saw its role as setting standards and auditing while delegating the routine work. The families would say oversight only counts if the regulator is independent of the company. If self-certification counts, the failures look like individual mistakes. If it doesn't, the failure was a structural one.

##### Ethical Analysis

For each issue, I refined the question, looked at who held the decision-making power, identified which ASME canons applied, and decided which one should win when they conflict, then answered the question.

**Protecting engineers who raise concerns.** When program management dismissed an engineer's concern about MCAS relying on one sensor, what escalation should that engineer have pursued, and what protections should Boeing have guaranteed? The engineer and Boeing management made the decisions, and pilots and passengers carried the risk. Loyalty and confidentiality to the employer (Canon 4) cannot override public safety (Canon 1). Canon 1 wins and takes precedence because the code calls public safety paramount, and that ranking holds in any engineering situation.

My answer is that the engineer should have put the concern in writing, escalated it internally, then gone to the FAA if it was still dismissed. Boeing should have guaranteed that doing so carried no career penalty, which federal law, AIR21, already requires on paper.

**Executive pay and schedule.** MAX program leaders, many of them being engineers, were rewarded for hitting a specific set of certification dates. How should they have weighed that against requests for more MCAS testing or design changes? Program leadership was the group that made the call, and pilots and passengers were the ones who carried all the risk. The conflict is financial incentives and the race against Airbus on one side, and conservative safety decisions on the other.

Canon 1 comes first, then Canon 4, which rules against conflicts of interest, because the pay structure rewarded the exact outcome that undermined safety. In my opinion, safety should have won. Leadership should have approved the extra MCAS testing and the two-sensor design, even if the cost was schedule time and added pilot training.

**Independent oversight.** Should FAA certification engineers have kept a review of a new system like MCAS instead of delegating it to Boeing-employed reps? FAA engineers and managers and Boeing's authorized representatives were the ones making the decisions, and the flying public carried the risk.

A Boeing employee acting for the FAA owes the regulator unbiased findings. Even though Boeing is paying them and the FAA itself is pulled between the efficiency of its regulation and independent checking, public safety always comes first and impartiality second. In a delegated role, an engineer's loyalty runs to the FAA, not to Boeing.

Unlike the first ranking, this one specifically applies to any delegated work. In my opinion, yes: MCAS was new and could move the horizontal stabilizer on its own, so FAA engineers should have reviewed it directly.

##### Constraints and Solutions

These constraints don't excuse what happened, but they explain why it was hard for any one engineer to act on the answers above.

**Constraints**

- **Career risk:** Speaking up was risky in a culture that rewarded cost and schedule. Pierson's experience shows that even a senior manager's warning would likely be turned down in order to keep timelines on track and costs down. With no board-level safety committee, concerns had no clear path to the top of the company.
- **Cost pressure:** Anything that added pilot training, including a disagree alert for a two-sensor design, had a direct commercial cost. Engineers felt that as schedule pressure, not as a choice about safety.
- **Split responsibility:** The work was divided among Boeing engineers, Boeing employees acting for the FAA, and FAA staff who knew little about the MCAS system that was implemented. Each group could assume someone else would catch a problem.
- **Missing information:** The earlier Lion Air crew's experience never reached the next crew, and the safety assessment assumed pilots would react faster than the alerts actually allowed.

**Solutions**

- At the individual level, engineers should know their escalation options, including AIR21, before they need them, and back up concerns with actual data in writing. Engineers working on the FAA's behalf need to treat that duty as the most important.
- Organizationally, safety needs a direct line to the board that schedule pressure can't override. Boeing's board created the permanent Aerospace Safety Committee in 2019 after the crashes. Pay should reward safety outcomes and not just delivery dates. Any change that expands a safety-critical system's authority should trigger a brand-new safety review.
- Systemically, delegated certification needs real independence. The Aircraft Certification, Safety, and Accountability Act of 2020 now requires that the FAA approve new ODA unit members (the employees who act for the FAA), makes it illegal for manufacturer supervisors to interfere with their work, and protects their ability to talk directly to the FAA. Certification should also assume realistic pilot reactions when several alerts go off at once, as the NTSB recommended.

##### Conclusion

The 737 MAX met the regulations and still failed. Working through the framework, all three of my answers come back to the same point. When cost and schedule pushed against safety, the things meant to protect it, like internal escalation, incentives, and independent review, were far too weak to push back. Compliance is the minimum, and an engineer's real job is to ask whether a design is actually safe for the people who are going to be using it or if it's just passing certification. Two habits from this class I plan to keep are separating what I know from what I'm assuming and deciding upfront which obligation wins when they conflict.

##### References

1. Komite Nasional Keselamatan Transportasi, *Aircraft Accident Investigation Report: PT. Lion Mentari Airlines Boeing 737-8 (MAX) PK-LQP*, KNKT.18.10.35.04, October 25, 2019.
2. Aircraft Accident Investigation Bureau, Federal Democratic Republic of Ethiopia, *Investigation Report on Accident to the B737-MAX8 Reg. ET-AVJ*, December 23, 2022.
3. Edward F. Pierson, Written Testimony before the U.S. House Committee on Transportation and Infrastructure, December 11, 2019.
4. Delaware Court of Chancery, *In re The Boeing Company Derivative Litigation*, September 7, 2021.
5. U.S. Department of Justice, *United States v. The Boeing Company*, Deferred Prosecution Agreement, January 7, 2021.
6. Federal Aviation Administration, *Summary of the FAA's Review of the Boeing 737 MAX*, November 18, 2020.
7. Joint Authorities Technical Review, *Boeing 737 MAX Flight Control System: Observations, Findings, and Recommendations*, October 11, 2019.
8. National Transportation Safety Board, *Safety Recommendation Report ASR-19-01: Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*, September 19, 2019.
9. U.S. Senate Committee on Commerce, Science, and Transportation, *Committee Investigation Report on FAA Aviation Safety Oversight*, December 18, 2020.
10. *Aircraft Certification, Safety, and Accountability Act*, Division V of Pub. L. 116-260, December 27, 2020. See [49 U.S.C. 44741](https://www.law.cornell.edu/uscode/text/49/44741) and [49 U.S.C. 44736](https://www.law.cornell.edu/uscode/text/49/44736).
11. Boeing, ["Boeing Board of Directors Reaffirm Company's Commitment to Safety"](https://boeing.mediaroom.com/2019-09-25-Boeing-Chairman-President-and-CEO-Dennis-Muilenburg-and-Boeing-Board-of-Directors-Reaffirm-Companys-Commitment-to-Safety), September 25, 2019.
12. ASME, *Code of Ethics of Engineers*.

*Header image: "Southwest Boeing 737-8 MAX N8831L planform" by 4300streetcar, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Southwest_Boeing_737-8_MAX_N8831L_planform.jpg), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
