# SureNest Referral & Bonus Link System

**Live page:** https://surenest.github.io/surenest-referral/
**Company:** SureNest Private Limited — *Sowing Trust, Growing Wealth*
**WhatsApp:** 98020 23536 · **Website:** https://surenest.in

Ye system bade platforms ke bonus/referral link jaisa hai, lekin apna version:
koi khel nahi, paisa lagana nahi. Sirf referral par **NEST loyalty points**.

## System kaise kaam karta hai (Hinglish me)

1. **Personal code banta hai** — Client/partner apna naam + mobile number dalta hai.
   Code banta hai jaise `SN-RAMESH-4821`. Code naam+number se hisaab karke banta hai,
   isliye same naam+number par har baar wahi code banta hai. Database ki zaroorat nahi.
2. **Personal link banta hai** — `https://surenest.github.io/surenest-referral/?ref=SN-RAMESH-4821`
   Link ke aakhir me `?ref=CODE` hi tracking ki jaan hai.
3. **Campaign naam (optional)** — Link me `&camp=diwali` jaisa naam bhi lag sakta hai,
   taaki pata chale lead kis campaign se aayi (diwali, dealer, dost...).
4. **Link khulne par** — Page code pehchan leta hai, upar banner me code dikhata hai,
   aur click ki ginti is browser me save karta hai (demo counter, localStorage).
5. **Requirement form** — Aane wala apna naam, mobile, kya chahiye, budget, area,
   size aur timeline bharta hai. "WhatsApp par bhejo" dabate hi poori jaankari
   referral code ke saath SureNest ke WhatsApp (98020 23536) par chali jati hai.
6. **Lead record** — Team CRM me lead ke saath referral code likh leti hai.
   Isi se pata chalta hai lead kis ke link se aayi.
7. **Bonus** — Usi lead ki deal close hone par code wale ko NEST points milte hain.

## Bonus slab (NEST loyalty points)

Hisaab: **₹1 lakh property value = 100 NEST**

| Property value | NEST points |
|---|---|
| ₹10 lakh | 1,000 |
| ₹50 lakh | 5,000 |
| ₹1 crore | 10,000 |
| ₹3 crore | 30,000 |

## Kya demo hai, kya asli hai

- **Asli kaam karta hai:** code banana, link banana, link se code pehchanna,
  campaign naam, form se WhatsApp par lead bhejna (code ke saath), link copy/share.
- **Demo hai:** click/code/lead counter — ye sirf usi phone/browser me ginata hai
  (localStorage), company ko dikhai nahi deta.
- **Aage ka step (backend):** asli tracking ke liye server/CRM jodna hoga jahan
  har click, har lead aur har code ka record company ke paas save ho, aur points
  ka hisaab (ledger) wahi rakha jaye. Tab tak WhatsApp message me aaya code hi record hai.

## Terms (saaf shabdon me)

- NEST sirf loyalty points hain — cash, share, coin ya investment nahi.
  Paisa lagana nahi padta, ye koi khel/jua nahi hai.
- Points tabhi milenge jab referral lead ki deal close hogi aur company confirm karegi.
- Points ka fayda/value company ke niyamon par hai; niyam badal sakte hain.
- Koi guarantee nahi. Final reward system legal advice ke baad hi lagu hoga.
- Farzi lead ya khud ko referral karne par points nahi milenge.

## Security

Is repo me koi API key, password ya token nahi hai. Page sirf HTML/JS hai,
koi backend nahi, koi data chupke se kahin nahi jata — lead sirf tab jati hai
jab user khud WhatsApp par Send dabata hai.
