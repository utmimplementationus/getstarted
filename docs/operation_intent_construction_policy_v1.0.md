# Policy on Operational Intent Construction

**Audience:** This policy applies to entities that create and/or process Operational Intents (OpInts or OIs).

This policy defines acceptable and normative practices for OI construction, regardless of operational use case. The Shared Airspace UTM Consortium expects that over time, technical capabilities will improve, leading to increasingly robust and efficient mechanisms for sharing airspace.

The following policy statements are intended to address lessons learned related to airspace efficiency during commercial and public safety operations. In addition, recognizing that many BVLOS drone operators may soon begin using services provided by Consortium members to comply with new regulations, these policy statements are written to provide clear delineations of acceptable practices for drone operators.

## OI Construction Policies

1. An OI should only be booked once the expected flight takeoff time, route, and area or destination is known.
   - Pre-booking to assure airspace access (when the actual flight route, time, destination, or area is not known) is an unacceptable practice.
2. Each OI should only contain volumes that are expected to be flown.
3. Each trajectory-based OI should be segmented into multiple volumes, and the duration of those volumes should be proportional to the expected flight time that would be spent within each volume.
4. Each OI should be constructed with horizontal and vertical bounds that accurately reflect the Operator's total system error (TSE) in relation to the expected aggregate conformance rate.
   - Additional discussion related to OI sizing in relation to TSE can be found in ASTM F3548-21, Sec. 4.3.
5. An OI should only be used for a single aircraft's flight.
   - This policy statement is not intended to apply to overlapping close-proximity operations associated with the same operator, so long as that operator has another mechanism to address UA-UA collision risk.
   - Successive or repeated flights should each have their own OI.
   - Flights that land for an indeterminate duration should have a separate OI for subsequent mission segments.
6. Each OI should have a total duration (beginning of first volume to end of last volume) reflective of the expected mission profile.
7. The Operator or USP should make a good faith effort to seek alternate routes when blocked because of a conflict.
8. The Operator or USP should not create OIs or volumes in such a way that has the effect of functioning as an airspace constraint.
9. When possible, OIs and/or volumes should be closed or released to improve efficiency.
   - OIs and/or volumes should be released if the operator is unable to initiate a mission as planned.
   - Volumes may be released individually or in groups during/after a mission. This could include groups of volumes, e.g., those associated with a given flight phase or segment.
10. A USS should not update the same Operational Intent (OI) more frequently than once every 30 seconds.

    This requirement could be enforced via DSS rate limiting.


Additional materials approved by the Operations and Technical Committees may specify metrics, bounding thresholds, and/or other quantitative criteria related to some or all of these policies.