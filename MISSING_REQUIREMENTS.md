# Missing Requirements – To Be Confirmed by Project Leader

> **These critical requirements are not yet defined. Implementation is blocked until answers are provided.**

---

## Open Requirement Questions

1. **What is the maximum update file size? Any chunked transfer support?**  
   _Needed to design FTP transfer and storage strategy._

2. **Where is CRC value stored? In database, manifest file, or hardcoded?**  
   _Affects integrity check implementation._

3. **What happens if CRC fails? Retry count? Rollback?**  
   _Defines error handling and recovery logic._

4. **Is VSome-IP used only for events or also for file metadata?**  
   _Impacts service interface design._

5. **What is the Service ID and Event ID for update notification?**  
   _Required for VSome-IP configuration._

6. **Does QNX support VSome-IP natively? Or do we need vsomeip-qnx port?**  
   _Determines build environment and dependencies._

7. **Is there a central database for update tracking? SQLite, MySQL, or file-based?**  
   _Needed for logging and audit trail._

8. **Should we log every step (download, CRC, install) with timestamp & device ID?**  
   _Defines logging scope and format._

9. **Is automatic reboot after update allowed? Or user confirmation needed?**  
   _Affects post-install behavior._

10. **Is there a rollback mechanism if update fails?**  
    _Critical for system safety._

11. **What are the success criteria for a complete update cycle?**  
    _Defines "done" for testing and validation._

---



