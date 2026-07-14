# Requirements
- Hardware flasher
- SC UART (Through modchip)
- SB UART (Optional)

# Hardware flashing

Download qcfw jig zip, then write following files into NOR flash at these offset:
- **Stagex.bin = 0x31000**
- **Stagex_aux.bin = 0xF21000**
- **CoreOS.bin = 0x0C0000**
- **CoreOS_2.bin = 0x7C0000**

# Remarry

**1. Enable logging (Optional)**
- Send syscon command: **w 48c02 2**
- Send syscon command: **w 48cf0 3**

**2. Enable remarry flag**
- Send syscon command: **w 48c07 0**

**3. Switch to jig firmware**
- Send syscon command: **w 48c24 ff**

**4. Remarry (first stage)**
- Turn on your console
- You should see this on your SB UART:

<pre>
booting ss_init.fself...
ss sdk-4.4.6
ss build date:	Thu Jun 20 00:50:07 JST 2013
ss revision:	5083 
sys revision:	49871 
[INFO]: sc_init START
[INFO]: 1...o
[INFO]: 2 skip
[INFO]: 3...o
[INFO]: 4.0.1...o    4.0.2...o    4.0.3...o    4.0.4...o
[INFO]: 4.1.1...o    4.1.2...o    4.1.3...o    4.1.4...o
[INFO]: pre5...o
[INFO]: skip 5, 6, 7, 8 (0x31)
[INFO]: sc_init SUCCESS
erasing core os in standby bank...
erasing core os in standby bank skipped.
</pre>

Or

<pre>
booting ss_init.fself...
ss sdk-4.4.6
ss build date:	Thu Jun 20 00:50:07 JST 2013
ss revision:	5083 
sys revision:	49871 
[INFO]: sc_init START
[INFO]: 1...o
[INFO]: 2 skip
[INFO]: 3...o
[INFO]: 4.0.1...o    4.0.2...o    4.0.3...o    4.0.4...o
[INFO]: 4.1.1...o    4.1.2...o    4.1.3...o    4.1.4...o
[INFO]: pre5...o
[INFO]: 5...o
[INFO]: 6...o
[INFO]: 7...o
[INFO]: 8...o (status 0x31)
[INFO]: sc_init SUCCESS
erasing core os in standby bank...
erasing core os in standby bank skipped.
</pre>

Then ambulance beep and shutdown by itself

**5. Switch to normal firmware**
- Send syscon command: **w 48c24 0**

**6. Enter FSM**
- Send syscon command: **w f05 1**
- Turn on your console once to apply, then shutdown manually after a while if it doesn't shutdown by itself

**7. Switch to jig firmware**
- Send syscon command: **w 48c24 ff**

**8. Remarry (second stage)**
- Turn on your console
- You should see this on your SB UART:

<pre>
booting ss_init.fself...
ss sdk-4.4.6
ss build date:	Thu Jun 20 00:50:07 JST 2013
ss revision:	5083 
sys revision:	49871 
[INFO]: sc_init START
[INFO]: 1...o
[INFO]: 2...o
[INFO]: 3...o
[INFO]: 4.0.1...o    4.0.2...o    4.0.3...o    4.0.4...o
[INFO]: 4.1.1...o    4.1.2...o    4.1.3...o    4.1.4...o
[INFO]: pre5...o
[INFO]: skip 5, 6, 7, 8 (0x31)
[INFO]: sc_init SUCCESS
erasing core os in standby bank...
erasing core os in standby bank skipped.
</pre>

Then ambulance beep and shutdown by itself

If you get **request_loading_spu_module failed** then you didn't enter FSM properly.

**9. Disable remarry flag**
- Send syscon command: **w 48c07 ff**

**10. Switch to normal firmware**
- Send syscon command: **w 48c24 0**

**11. Exit FSM**
- Send syscon command: **w f05 0**
- Turn on your console once to apply, then shutdown manually after a while if it doesn't shutdown by itself

**12. Disable logging (Optional)**
- Send syscon command: **w 48c02 5**
- Send syscon command: **w 48cf0 ff**

Turn on your console, enter safe mode then install firmware normally **TWICE in a row**

After this your console should be fully functional