# MIP Staff Desk — Firebase setup checklist (မြန်မာ)

ဤလမ်းညွှန်သည် `blueprint/v1-bootstrap` branch အတွက် ဖြစ်သည်။ Firebase Project နှင့် Service Account ကို မိမိအကောင့်တွင် ကိုယ်တိုင် စီမံပါ။ Password၊ private key JSON သို့မဟုတ် API secret ကို ChatGPT chat ထဲသို့ မပို့ပါနှင့်။

## ၁။ Project ကို စစ်ဆေးပါ

1. Firebase Console ထဲတွင် `project-e9f6d983-90c8-4917-81e` Project ကို ရွေးပါ။
2. Repository root ရှိ `firebase-applet-config.json` သည် App အတွက် အဓိက Config ဖြစ်သည်။ Netlify build က ZIP အတွင်းရှိ project အဟောင်း config ကို ဤဖိုင်ဖြင့် အစားထိုးသည်။
3. Config ထဲက `projectId` သည် `project-e9f6d983-90c8-4917-81e` ဖြစ်ပြီး `firestoreDatabaseId` သည် `(default)` ဖြစ်ရမည်။
4. Firebase Console ထဲတွင် အဲဒီ Project အောက်ရှိ `(default)` Firestore database ကို အသုံးပြုပါ။ Project ID နဲ့ Database ID မတူညီသော အရာများဖြစ်သည်။

## ၂။ Google Sign-In ဖွင့်ပါ

1. Firebase Console → **Authentication → Sign-in method** ကို ဝင်ပါ။
2. **Google** provider ကို Enable လုပ်ပါ။
3. Netlify deploy အောင်မြင်ပြီးမှ ရရှိလာသော `your-site.netlify.app` hostname ကို Authentication → Settings → Authorized domains ထဲသို့ ထည့်ပါ။
4. Google OAuth error ပြနေသေးလျှင် Firebase Console ရှိ Google provider/OAuth settings အတွက် authorized domain နှင့် redirect configuration ကို ပြန်စစ်ပါ။

## ၃။ Firestore Security Rules တင်ပါ

1. Firebase Console → **Firestore Database → Rules** ကို ဝင်ပါ။
2. Repository ၏ root ထဲရှိ `firestore.rules` ကိုဖွင့်ပါ။
3. Rules editor ထဲရှိ စာသားအားလုံးကို ထိုဖိုင်၏ စာသားဖြင့် အစားထိုးပါ။
4. **Publish** ကိုနှိပ်ပါ။

သတိပြုရန် — ဤ rules version သည် allowlist config document မရှိလျှင် bootstrap administrator မဟုတ်သော account များကို fail-closed လုပ်ထားသည်။ အဲဒါကြောင့် config မဖန်တီးရသေးသည့် အချိန်မှာ သာမန် staff account များကို ခွင့်မပြုပါ။ Bootstrap administrator က ဝင်ပြီး Admin Security ထဲတွင် allowlist ကို enable လုပ်ကာ staff email-үүдийг တစ်ခုချင်း ထည့်ပေးရမည်။

ဤဖိုင်ကို GitHub ထဲ ထည့်ထားရုံဖြင့် Firebase Project ထဲသို့ rules မတင်သေးပါ။ Firebase Console မှာ Publish လုပ်ပြီးမှ အာဏာသက်ရောက်မည်။

## ၄။ Netlify အတွက် Firebase Admin credential ပြင်ဆင်ပါ

Netlify Functions က Firebase ID Token ကို verify လုပ်ဖို့ server-side Admin SDK credential လိုအပ်သည်။

1. Firebase Console → **Project settings → Service accounts** ကို ဝင်ပါ။
2. Project မှန်ကြောင်း ထပ်စစ်ပါ။
3. **Generate new private key** ကိုနှိပ်ပြီး JSON key file ကို Download လုပ်ပါ။
4. ထိုဖိုင်ကို လုံခြုံစွာ သိမ်းပါ။ GitHub repo ထဲမတင်ပါနှင့်။ ChatGPT ထဲသို့ မပို့ပါနှင့်။
5. Netlify → Project configuration → Environment variables ထဲတွင် အောက်ပါ variable များကို ထည့်ပါ။

| Variable | ဘယ်ကရမလဲ |
|---|---|
| `FIREBASE_PROJECT_ID` | `firebase-applet-config.json` ထဲက `projectId` |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Download လုပ်ထားသော Service Account JSON ဖိုင်၏ အကြောင်းအရာ အပြည့်အစုံ |
| `ALLOWED_STAFF_EMAILS` | API သုံးခွင့်ပေးမည့် staff Google email များကို comma ဖြင့် ခွဲရေးရန် |

`ALLOWED_STAFF_EMAILS` မထည့်ထားလျှင် API သည် ပိတ်ထားမည်။ App ၏ ပထမဆုံး Administrator account နှင့် ခွင့်ပြုမည့် staff account များကိုသာ comma ဖြင့် ခွဲထည့်ပါ။ ထိုစာရင်းကို App အတွင်းရှိ Firestore Allowlist နှင့်လည်း သီးခြားညှိထားပါ။

Google က Service Account private key များကို အလွန်လုံခြုံစွာ ထိန်းသိမ်းရန် အကြံပြုထားသည်။ အသေးစိတ်ကို [Firebase Admin SDK setup](https://firebase.google.com/docs/admin/setup) တွင် ဖတ်ပါ။

## ၅။ Bootstrap Administrator ကို အတည်ပြုပါ

မူရင်း Source မှာ ပထမဆုံး Admin အတွက် သတ်မှတ်ထားသော Google account တစ်ခု ရှိသည်။ အဲဒီ account ကို App ပိုင်ရှင်က ထိန်းချုပ်နိုင်ကြောင်း မစတင်မီ အတည်ပြုပါ။ မထိန်းချုပ်နိုင်လျှင် Source code နှင့် `firestore.rules` နှစ်နေရာလုံးမှာ တရားဝင်ပိုင်ရှင်၏ account ဖြင့် သီးသန့်ပြောင်းပြီးမှ Deploy လုပ်ရမည်။ ဒီ account ရဲ့ email ကို public issue/comment/chat ထဲမှာ မဖော်ပြပါနှင့်။

## ၆။ လုံခြုံရေး စစ်ဆေးချက်

- Firestore rules တွင် allowlist မရှိလျှင် ဝင်ခွင့်မပေးပါ။
- Admin Security ထဲတွင် allowlist ကို On လုပ်ပြီး staff ကို အတည်ပြုထည့်ပါ။
- `ALLOWED_STAFF_EMAILS` ထဲတွင်လည်း API အသုံးပြုမည့် staff များကိုသာ ထည့်ပါ။
- မူရင်း Firestore data မရှိမဖြစ် အရေးကြီးနေပါက rules မပြောင်းမီ backup/export ပြုလုပ်ပါ။
- စမ်းသပ်ရာတွင် synthetic/test data သာ အသုံးပြုပါ။

## ၇။ Gemini AI ကို အရင်ပိတ်ထားရန်

`ENABLE_GEMINI_AI` ကို မထည့်ပါနှင့်။ အဲဒီအချိန် AI API က Gemini သို့ request မပို့ပါ။ Gemini Free Tier တွင် အသုံးပြုသူတင်ပို့သော content ကို Google products တိုးတက်စေရန် အသုံးပြုနိုင်ကြောင်း Google က ဖော်ပြထားသည်။ ထို့ကြောင့် အမှန်တကယ် NRC၊ Passport၊ မှတ်ပုံတင်၊ applicant photo၊ audio သို့မဟုတ် လျှို့ဝှက်စာရွက်စာတမ်းများကို Free-tier Gemini သို့ မပို့ပါနှင့်။ တာဝန်ရှိ data owner ၏ အတည်ပြုချက် မရမချင်း AI ကို ပိတ်ထားပါ။
