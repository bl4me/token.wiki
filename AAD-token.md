

# Office
Install Office suite (Word, Excel, Outlook) with `Office 2013-2021 C2R Install + Lite v7.5.0.3 password 2023`
You can find it on Telegram  `Office 2013-2021 C2R Install + Lite v7.5.0.3 password 2023.7z`

Install beta channel if you want to have the symbols available after

https://msrc.microsoft.com/blog/2022/08/microsoft-office-to-publish-symbols-starting-august-2022/

https://learn.microsoft.com/en-us/officeupdates/update-history-beta-channel
> Office Beta Channel versions and builds
> If you're enrolled in the Insider level you get frequent updates with new features and improvements. The following list shows a history of recent Beta Channel versions and builds, with the most recently released build listed first. New builds contain all the updates contained in previous builds.
> To find release notes, see Insider release notes for Office for Windows desktop.
> July 26, 2023
> Version 2308 (Build 16721.20002)

# TokenBroker

Located at 
`C:\Users\admin\AppData\Local\Microsoft\TokenBroker\Cache`
We know how to deal with these DPAPI protected access tokens. As they name imply they are only valid for one hour.

Managed by `c:\windows\system32\Windows.Security.Authentication.Web.Core.dll`

Example of acall stack where winword.exe stores a token:
```
0	FLTMGR.SYS	FltpPerformPreCallbacksWorker + 0x37b	0xfffff8030ef4939b	C:\Windows\System32\drivers\FLTMGR.SYS
1	FLTMGR.SYS	FltpPassThroughInternal + 0xd1	0xfffff8030ef48e21	C:\Windows\System32\drivers\FLTMGR.SYS
2	FLTMGR.SYS	FltpCreate + 0x30f	0xfffff8030ef7efdf	C:\Windows\System32\drivers\FLTMGR.SYS
3	ntoskrnl.exe	IofCallDriver + 0x55	0xfffff80310ad3745	C:\Windows\system32\ntoskrnl.exe
4	ntoskrnl.exe	IopParseDevice + 0x8c3	0xfffff80310fce483	C:\Windows\system32\ntoskrnl.exe
5	ntoskrnl.exe	ObpLookupObjectName + 0xb47	0xfffff80310f759b7	C:\Windows\system32\ntoskrnl.exe
6	ntoskrnl.exe	ObOpenObjectByNameEx + 0x1f2	0xfffff80310f74922	C:\Windows\system32\ntoskrnl.exe
7	ntoskrnl.exe	NtQueryAttributesFile + 0x1c0	0xfffff80310e94ed0	C:\Windows\system32\ntoskrnl.exe
8	ntoskrnl.exe	KiSystemServiceCopyEnd + 0x25	0xfffff80310c439e5	C:\Windows\system32\ntoskrnl.exe
9	ntdll.dll	NtQueryAttributesFile + 0x14	0x7ffa2d36f4f4	C:\Windows\SYSTEM32\ntdll.dll
10	AppVIsvSubsystems64.dll	VirtualizeCurrentThread + 0x8cfc8	0x7ffa0fb85268	C:\Program Files\Microsoft Office\root\Office16\AppVIsvSubsystems64.dll
11	AppVIsvSubsystems64.dll	VirtualizeCurrentThread + 0x8105b	0x7ffa0fb792fb	C:\Program Files\Microsoft Office\root\Office16\AppVIsvSubsystems64.dll
12	AppVIsvSubsystems64.dll	VirtualizeCurrentThread + 0x7b137	0x7ffa0fb733d7	C:\Program Files\Microsoft Office\root\Office16\AppVIsvSubsystems64.dll
13	AppVIsvSubsystems64.dll	VirtualizeCurrentThread + 0x7dc4e	0x7ffa0fb75eee	C:\Program Files\Microsoft Office\root\Office16\AppVIsvSubsystems64.dll
14	KERNELBASE.dll	GetFileAttributesW + 0x81	0x7ffa2acfc421	C:\Windows\System32\KERNELBASE.dll
15	KERNELBASE.dll	PathFileExistsW + 0x2b	0x7ffa2ad077db	C:\Windows\System32\KERNELBASE.dll
16	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::Security::Authentication::TokenBroker::StoredObjectInfo::OpenFileForAccess + 0x156	0x7ffa0cfb67e6	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
17	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::Security::Authentication::TokenBroker::StoredObjectInfo::WriteBytes + 0x106	0x7ffa0cfb6506	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
18	Windows.Security.Authentication.Web.Core.dll	WriteTokenCacheEntry + 0xcf	0x7ffa0cfabb4b	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
19	Windows.Security.Authentication.Web.Core.dll	SetCachedTokenResponses + 0x4e2	0x7ffa0cfaa562	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
20	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::Security::Authentication::TokenBroker::AddWebTokenResponsesToCache + 0x26b	0x7ffa0cfa894b	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
21	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::WriteTokenResponseCache + 0x2c2	0x7ffa0cfa13c2	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
22	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::DoClientHeavyWork + 0x697	0x7ffa0cfa0a07	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
23	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::DoWork + 0x86	0x7ffa0cf9e8d6	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
24	Windows.Security.Authentication.Web.Core.dll	<lambda_61d67db8f544e462467cca7e2ca25af9>::operator()<Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult> > + 0x9f	0x7ffa0cfcf373	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
25	Windows.Security.Authentication.Web.Core.dll	?Run@?$COperationLambdaVar@$00V<lambda_61d67db8f544e462467cca7e2ca25af9>@@V?$CMarshaledInterfaceResult@UIWebTokenRequestResult@Core@Web@Authentication@Security@Windows@@@Internal@Windows@@$$V@Internal@Windows@@UEAAJW4AsyncStage@23@JAEAV?$CMarshaledInterfaceResult@UIWebTokenRequestResult@Core@Web@Authentication@Security@Windows@@@23@@Z + 0x19	0x7ffa0cfcfe29	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
26	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::AsyncOperation<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>,Windows::Internal::ComTaskPoolHandler,Windows::Internal::INilDelegate,Microsoft::WRL:: + 0x84	0x7ffa0cfb81b4	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
27	SHCORE.dll	SHTaskPoolQueueTask + 0x227	0x7ffa2d1883a7	C:\Windows\System32\SHCORE.dll
28	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::AsyncOperation<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>,Windows::Internal::ComTaskPoolHandler,Windows::Internal::INilDelegate,Microsoft::WRL:: + 0x90	0x7ffa0cfc5a40	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
29	Windows.Security.Authentication.Web.Core.dll	Microsoft::WRL::AsyncBase<Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Microsoft::WRL::Details::Nil,1,Microsoft::WRL::AsyncOptions<-1,0,&GUID_CAUSALITY_WINDOWS_PLATFORM_ID,2> >::Start + 0x81	0x7ffa0cfb84a1	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
30	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::MakeAsyncHelper<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Internal::INilDelegate,Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>,Windows::Internal::ComTaskPoolHandler,Microsoft::WRL: + 0x6f	0x7ffa0cf87bbf	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
31	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::MakeStagedAsyncOperation<Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>,Windows::Security::Authentication::Web::Core::WebTokenRequestResult * __ptr64,Windows::Internal::ComTaskPoolHandler,<lambda_61d67db8f544e462467cca7e2ca25af9> > + 0x58	0x7ffa0cfcf7bc	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
32	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CWebAuthenticationCoreManager::GetTokenSilentlyAsync + 0x4c3	0x7ffa0cf92943	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
33	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CCoreFindAllAccountsOperation::DoWork + 0x2dd	0x7ffa0cfbe29d	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
34	Windows.Security.Authentication.Web.Core.dll	<lambda_af9c0611c209d8108abc0f1f3f243782>::operator()<Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IFindAllAccountsResult> > + 0x6a	0x7ffa0cfcec9a	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
35	Windows.Security.Authentication.Web.Core.dll	?Run@?$COperationLambdaVar@$00V<lambda_af9c0611c209d8108abc0f1f3f243782>@@V?$CMarshaledInterfaceResult@UIFindAllAccountsResult@Core@Web@Authentication@Security@Windows@@@Internal@Windows@@$$V@Internal@Windows@@UEAAJW4AsyncStage@23@JAEAV?$CMarshaledInterfaceResult@UIFindAllAccountsResult@Core@Web@Authentication@Security@Windows@@@23@@Z + 0x19	0x7ffa0cfcfe59	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
36	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::AsyncOperation<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::FindAllAccountsResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::FindAllAccountsResult *>,Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IFindAllAccountsResult>,Windows::Internal::ComTaskPoolHandler,Windows::Internal::INilDelegate,Microsoft::WRL:: + 0x84	0x7ffa0cfb7d24	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
37	SHCORE.dll	WorkThreadManager::CThread::ThreadProc + 0x26a	0x7ffa2d1892ba	C:\Windows\System32\SHCORE.dll
38	SHCORE.dll	WorkThreadManager::CThread::s_ExecuteThreadProc + 0x22	0x7ffa2d188126	C:\Windows\System32\SHCORE.dll
39	SHCORE.dll	<lambda_9844335fc14345151eefcc3593dd6895>::<lambda_invoker_cdecl> + 0x11	0x7ffa2d187f31	C:\Windows\System32\SHCORE.dll
40	KERNEL32.DLL	BaseThreadInitThunk + 0x1d	0x7ffa2bdf26ad	C:\Windows\System32\KERNEL32.DLL
41	ntdll.dll	RtlUserThreadStart + 0x28	0x7ffa2d32aa68	C:\Windows\SYSTEM32\ntdll.dll
```


# The story

I was Burping my Windows 10 VM and notice these HTTP request and response:

![image](https://github.com/bl4me/token/assets/69395474/f0296c85-cf9d-439d-aeaf-fb5334b52849)

And
![image](https://github.com/bl4me/token/assets/69395474/1fdb632a-d1e1-4684-9f8e-fcf0916d878f)


Full request:
```
POST /common/oauth2/token HTTP/1.1
Host: login.microsoftonline.com
Cookie: fpc=AtLuqEC-PtVLkkIVRkfbtB8; x-ms-gateway-slice=estsfd; stsservicecookie=estsfd
Accept: */*
Content-Type: application/x-www-form-urlencoded
Client-Request-Id: 60e8ca52-8eef-4400-ac04-cb8a2114dcf1
Return-Client-Request-Id: true
Tb-Aad-Device-Family: 3
Tb-Aad-Env-Id: 10.0.19041.3155
Accept-Language: en-US
Accept-Encoding: gzip, deflate
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36 Edge/18.19045
Content-Length: 3069
Cache-Control: no-cache
Connection: close

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer&request=eyJrZGZfdmVyIjoyLCJjdHgiOiJSRXYwRG9BVDN0dWdZT1FJT2JGd2pmS0ZZMlVYWlwvZnYiLCJhbGciOiJIUzI1NiJ9.eyJ3aW5fdmVyIjoiMTAuMC4xOTA0MS4zMTU1IiwidGJpZHYyIjoiQUFFR0FRREtva3pVNGtVR2xPZis2TkVvNkpIV05zWmZHTVM3K1FYSVhnSHpiQVRPSlwvTldFT3NHdThha09CMTViRkJ3dm9maTNta3BDRVFSMytEaGhqa2djSzBpaG1XXC9hSmZDVk9RWEl1VEExM0s2R0RLUkp6akM0YnJ6WlprV0ZrTHpRbWN0NTdReTVNTTB4UjV6U09sNUVseTFST2dWalhGZ25vMUhiazBKNEFMT1J1bm1qalwvcHBtSmZpcG1YaVJvRlRlVFwvclYrVlBiR0FMV0dEXC9EKzhRMjdMblFyMEtyTDJiTUY1dnp4a3dTbFhPM3FpOW5EVXMzcDRRdFJ2d3BiQlMweWpXcXBXU2VrUkhoUVBKenBPUHQ0OG1maU9TUWNOblRGdCt6M0xjMHFqSkVjOHRwVVJjY3RvYWkyQWFFbjhmNlZnMGo0V0ZVeWtKRHZ3cURGVTl0XC9GQXdFQUFRPT0iLCJzY29wZSI6Im9wZW5pZCBhemEiLCJyZXNvdXJjZSI6Imh0dHBzOlwvXC9vZmZpY2VhcHBzLmxpdmUuY29tIiwicmVxdWVzdF9ub25jZSI6IkF3QUJBQUVBQUFBQ0FPel9CUUQwXzBGaXlGbWc4S2ZUV1RFR2JFdXpKZ1pkNWlMdi1RTTBGMFVpVzJ2UVJXYVhYVnhyR3ZrRG96d3BhMV9zTk5KMFZxNXlwREJ4MlVabWxnZzFCOTFvbDRFZ0FBIiwicmVmcmVzaF90b2tlbiI6IjAuQVN3QUpfWlNVOEhua0VDcG9Bdkx4UEhNMXFKaGh5YnpBOTlBaW92RDJ5UVVXMnNzQUdBLkFnQUJBQUFBQUFELS1ETEEzVk83UXJkZGdKZzdXZXZyQWdEc193UUE5UDh1U19WNElRanRLQ2twU0o2blBzS1cyYjJTNFczVUVhTnROZVQ5WS1ha2tvSGMtQTZCWjg2Q3d2cmxfUHhBT2FQQU51Ri1CTXlOZF9RRnZPTkpCcnJtT2dGNzd3UzhYTGlzbFNFVXdIc0hlcEJUTlNKVDBITW9mcUwzVlhkUTduYlV1a1NpeDAydHZfU2h5M2FZMV94cmVjR2J3ZFg0bFdSMkttY3l5THM1eE1sNmFMdmlLWTQ3WmRfX0ZDSGF3bW9KWDFFejVNUGtLM25LUzhreFZSb2ZYNHM1MEhZamlGdEFRSmFyeGhwRV9ILUZIZFdxOEtZNjd2M2t3RWd1ZnYtc3QyeXJBbTZMeUU2V3RuME1rQmx0THFqUHRzTnZlN25fSUdHUE9hbFhxbHJNUE5IaVBHR3VSZHlvWHk1UThFUzJRNTBhTmI5Z0JURHBKYkZsTERhNW84SlVyTjFGRXUxMjdlZTBrUkZaTXVVU1BQdGJYZHQwVlB4Tnd0OGZRaXgyRjFsS3g2ZXZma1ZtRlNvUVNDU3ZOZjZibXN4WkVSNjlkZ2dxdU55aHFsOVRVb2ZMSkgzeEE1R1Y3T09WRXpPVjNYVzlzaWRyemtGQ0JpcGRmTlFsZ1pDYnRCWTZQUmNmME53WWJvMXUyejRWN21oc0g2ZEZRZ0JRQ0o5ZDJBRkRIQTIzcklfcklITVppYUNUbEY3WGxPWkFLaGJaczVwN3VZcWRPcVQxXzQ3WkROT1lOUWhUamswYmFLZ205VnFidFlCZ1E4T3RTMlUzRVR2OVN1UE43U2JsaTRYcVIyQzlDMk9mVWxKbFVWX1l5bXJuVUNWVTBZRVRhbExQSjk1NW1OallOc05feXR1Z0tIUHFRUmtzSWE1c1NDSE9yMTUtUzVweEdQa0FzQzlXaWdjU2VoYU5uakNwM2JfMHRsel9kRHFrMkk3dV9DVzdsZmNTLTBVUDdrS2lSX3BkcHpzbUFxdEUzSEVjWm5pQlZycjNuREVPZmd5SDVUOFZHckZMVXNTb3RHaVB0Zk9tc3RTRTRJUlpjWVp1N3JKeXRQbDZmMHFsUnVRa2Qyb3RGUGZ5bkdTSDhwTU9tQWRsMEVRWkVPNXhlLWdYNWs5R1pXSnVVekp3Y1htTmhVNDJlSVBpRWNjVVhacUNjaS04Z3hreHpOODlPN0RqaGVaQ2VLTC1Mcjl2ZFRCUHd5ZGw4QWFwcUkxSkhiUWc5XzhnLWFLWTZqZi0tY2IxT2lQZjdsdlhDd3AzR3U3eDV6dGZyVEFOdkIxLVp3TmpDNU1WS2RrOGhzZGZrSHFxUFJ3cmdmM09QQ1VOenp6VkJDX25ndDBTS25WVTJ6Q1p6aU1xb002S19CMmNLRldNUm4yVzhYR3kzNm96Q3RseG9BQjcxN21oaktjQkRnUG5FYzV5Q25MNHlWUm1SQ3QtZnQzdUpaaUQiLCJyZWRpcmVjdF91cmkiOiJtcy1hcHB4LXdlYjpcL1wvTWljcm9zb2Z0LkFBRC5Ccm9rZXJQbHVnaW5cL2QzNTkwZWQ2LTUyYjMtNDEwMi1hZWZmLWFhZDIyOTJhYjAxYyIsImlzcyI6ImFhZDpicm9rZXJwbHVnaW4iLCJncmFudF90eXBlIjoicmVmcmVzaF90b2tlbiIsImNsaWVudF9pZCI6ImQzNTkwZWQ2LTUyYjMtNDEwMi1hZWZmLWFhZDIyOTJhYjAxYyIsImF1ZCI6ImxvZ2luLm1pY3Jvc29mdG9ubGluZS5jb20ifQ.Rz7vMs5ve3HbYAckBl3fH9I9fmhcgU88vJqYJTRXvLs&client_info=1&windows_api_version=2.0.1&claims=%7b%22access_token%22%3a%7b%22xms_cc%22%3a%7b%22values%22%3a%5b%22CP1%22%5d%7d%7d%7d&msafed=0
```

Decoded content:
```
{"win_ver":"10.0.19041.3155","tbidv2":"AAEGAQDKokzU4kUGlOf+6NEo6JHWNsZfGMS7+QXIXgHzbATOJ\/NWEOsGu8akOB15bFBwvofi3mkpCEQR3+DhhjkgcK0ihmW\/aJfCVOQXIuTA13K6GDKRJzjC4brzZZkWFkLzQmct57Qy5MM0xR5zSOl5Ely1ROgVjXFgno1Hbk0J4ALORunmjj\/ppmJfipmXiRoFTeT\/rV+VPbGALWGD\/D+8Q27LnQr0KrL2bMF5vzxkwSlXO3qi9nDUs3p4QtRvwpbBS0yjWqpWSekRHhQPJzpOPt48mfiOSQcNnTFt+z3Lc0qjJEc8tpURcctoai2AaEn8f6Vg0j4WFUykJDvwqDFU9t\/FAwEAAQ==","scope":"openid aza","resource":"https:\/\/officeapps.live.com","request_nonce":"AwABAAEAAAACAOz_BQD0_0FiyFmg8KfTWTEGbEuzJgZd5iLv-QM0F0UiW2vQRWaXXVxrGvkDozwpa1_sNNJ0Vq5ypDBx2UZmlgg1B91ol4EgAA","refresh_token":"0.ASwAJ_ZSU8HnkECpoAvLxPHM1qJhhybzA99AiovD2yQUW2ssAGA.AgABAAAAAAD--DLA3VO7QrddgJg7WevrAgDs_wQA9P8uS_V4IQjtKCkpSJ6nPsKW2b2S4W3UEaNtNeT9Y-akkoHc-A6BZ86Cwvrl_PxAOaPANuF-BMyNd_QFvONJBrrmOgF77wS8XLislSEUwHsHepBTNSJT0HMofqL3VXdQ7nbUukSix02tv_Shy3aY1_xrecGbwdX4lWR2KmcyyLs5xMl6aLviKY47Zd__FCHawmoJX1Ez5MPkK3nKS8kxVRofX4s50HYjiFtAQJarxhpE_H-FHdWq8KY67v3kwEgufv-st2yrAm6LyE6Wtn0MkBltLqjPtsNve7n_IGGPOalXqlrMPNHiPGGuRdyoXy5Q8ES2Q50aNb9gBTDpJbFlLDa5o8JUrN1FEu127ee0kRFZMuUSPPtbXdt0VPxNwt8fQix2F1lKx6evfkVmFSoQSCSvNf6bmsxZER69dggquNyhql9TUofLJH3xA5GV7OOVEzOV3XW9sidrzkFCBipdfNQlgZCbtBY6PRcf0NwYbo1u2z4V7mhsH6dFQgBQCJ9d2AFDHA23rI_rIHMZiaCTlF7XlOZAKhbZs5p7uYqdOqT1_47ZDNOYNQhTjk0baKgm9VqbtYBgQ8OtS2U3ETv9SuPN7Sbli4XqR2C9C2OfUlJlUV_YymrnUCVU0YETalLPJ955mNjYNsN_ytugKHPqQRksIa5sSCHOr15-S5pxGPkAsC9WigcSehaNnjCp3b_0tlz_dDqk2I7u_CW7lfcS-0UP7kKiR_pdpzsmAqtE3HEcZniBVrr3nDEOfgyH5T8VGrFLUsSotGiPtfOmstSE4IRZcYZu7rJytPl6f0qlRuQkd2otFPfynGSH8pMOmAdl0EQZEO5xe-gX5k9GZWJuUzJwcXmNhU42eIPiEccUXZqCci-8gxkxzN89O7DjheZCeKL-Lr9vdTBPwydl8AapqI1JHbQg9_8g-aKY6jf--cb1OiPf7lvXCwp3Gu7x5ztfrTANvB1-ZwNjC5MVKdk8hsdfkHqqPRwrgf3OPCUNzzzVBC_ngt0SKnVU2zCZziMqoM6K_B2cKFWMRn2W8XGy36ozCtlxoAB717mhjKcBDgPnEc5yCnL4yVRmRCt-ft3uJZiD","redirect_uri":"ms-appx-web:\/\/Microsoft.AAD.BrokerPlugin\/d3590ed6-52b3-4102-aeff-aad2292ab01c","iss":"aad:brokerplugin","grant_type":"refresh_token","client_id":"d3590ed6-52b3-4102-aeff-aad2292ab01c","aud":"login.microsoftonline.com"fQ
```
This VM is not AAD joined, only Office apps are using this account. Then refresh_token must come from somewhere.

After some debugging and tracing i found out those requests came from a process named BackgroundTaskHost.exe started with this command line `"C:\WINDOWS\system32\BackgroundTaskHost.exe" -ServerName:BackgroundTaskHost.WebAccountProvider`.
Most of the job is done by `C:\Windows\SystemApps\Microsoft.AAD.BrokerPlugin_cw5n1h2txyewy\AAD.core.dll` but we will talk more about it later.

Those requests are only emitted when I start an application like winword.exe or excel.exe. The process wants to get some access_token from a refresh_token but unfortunately this one is expired so it retries every time.

I spent some time tracing winword.exe. The BackgroundTaskHost.exe is started inside this trace, from the `windows.security.authentication.web.core.Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TrySilent` function:
```
00000033CECFEC58 00007FFA0CFA09EC 00007FFA0CFA7BFB 300  System windows.security.authentication.web.core.Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TrySilent+38B
00000033CECFEF58 00007FFA0CF9E8D6 00007FFA0CFA09EC A0   System windows.security.authentication.web.core.private: long __cdecl Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::DoClientHeavyWork(void)+67C
00000033CECFEFF8 00007FFA0CFCF373 00007FFA0CF9E8D6 90   System windows.security.authentication.web.core.Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::DoWork+86
00000033CECFF088 00007FFA0CFCFE29 00007FFA0CFCF373 30   System windows.security.authentication.web.core.??$?RV?$CMarshaledInterfaceResult@UIWebTokenRequestResult@Core@Web@Authentication@Security@Windows@@@Internal@Windows@@@<lambda_61d67db8f544e462467cca7e2ca25af9>@@QEAA?A_PW4AsyncStage@Internal@Windows@@JAEAV?$CMarshaledInterfaceResult@UIWebTokenRequestRes
00000033CECFF0B8 00007FFA0CFB81B4 00007FFA0CFCFE29 70   System windows.security.authentication.web.core.public: virtual long __cdecl Windows::Internal::COperationLambdaVar<1, class <lambda_61d67db8f544e462467cca7e2ca25af9>, class Windows::Internal::CMarshaledInterfaceResult<struct Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>>::Run(e
00000033CECFF128 00007FFA2D1883A7 00007FFA0CFB81B4 70   System windows.security.authentication.web.core.Windows::Internal::AsyncOperation<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenReques
00000033CECFF198 00007FFA0CFC5A40 00007FFA2D1883A7 40   System shcore.SHTaskPoolQueueTask+227
00000033CECFF1D8 00007FFA0CFB84A1 00007FFA0CFC5A40 C0   System windows.security.authentication.web.core.Windows::Internal::AsyncOperation<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenReques
00000033CECFF298 00007FFA0CF87BBF 00007FFA0CFB84A1 40   System windows.security.authentication.web.core.Microsoft::WRL::AsyncBase<Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Microsoft::WRL::Details::Nil,1,Microsoft::WRL::AsyncOptions<-1,0,&GUID_CAUSALITY_WINDOWS_PLATFORM_ID,2> >
00000033CECFF2D8 00007FFA0CFCF7BC 00007FFA0CF87BBF 40   System windows.security.authentication.web.core.Windows::Internal::MakeAsyncHelper<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenReque
00000033CECFF318 00007FFA0CF92943 00007FFA0CFCF7BC 470  System windows.security.authentication.web.core.long __cdecl Windows::Internal::MakeStagedAsyncOperation<class Windows::Internal::CMarshaledInterfaceResult<struct Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>, class Windows::Security::Authentication::Web::Core::WebTokenRequestRe
00000033CECFF788 00007FFA0CFBE29D 00007FFA0CF92943 150  System windows.security.authentication.web.core.Windows::Security::Authentication::Web::Core::CWebAuthenticationCoreManager::GetTokenSilentlyAsync+4C3
00000033CECFF8D8 00007FFA0CFCEC9A 00007FFA0CFBE29D 90   System windows.security.authentication.web.core.Windows::Security::Authentication::Web::Core::CCoreFindAllAccountsOperation::DoWork+2DD
00000033CECFF968 00007FFA0CFCFE59 00007FFA0CFCEC9A 30   System windows.security.authentication.web.core.??$?RV?$CMarshaledInterfaceResult@UIFindAllAccountsResult@Core@Web@Authentication@Security@Windows@@@Internal@Windows@@@<lambda_af9c0611c209d8108abc0f1f3f243782>@@QEAA?A_PW4AsyncStage@Internal@Windows@@JAEAV?$CMarshaledInterfaceResult@UIFindAllAccountsRes
00000033CECFF998 00007FFA0CFB7D24 00007FFA0CFCFE59 70   System windows.security.authentication.web.core.public: virtual long __cdecl Windows::Internal::COperationLambdaVar<1, class <lambda_af9c0611c209d8108abc0f1f3f243782>, class Windows::Internal::CMarshaledInterfaceResult<struct Windows::Security::Authentication::Web::Core::IFindAllAccountsResult>>::Run(e
00000033CECFFA08 00007FFA2D1892BA 00007FFA0CFB7D24 2A0  System windows.security.authentication.web.core.Windows::Internal::AsyncOperation<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::FindAllAccountsResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::FindAllAccount
00000033CECFFCA8 00007FFA2D188126 00007FFA2D1892BA 40   System shcore.private: void __cdecl WorkThreadManager::CThread::ThreadProc(void)+26A
00000033CECFFCE8 00007FFA2D187F31 00007FFA2D188126 30   System shcore.private: static class wil::unique_any_t<class wil::details::unique_storage<struct wil::details::resource_policy<struct HINSTANCE__*, int (__cdecl *)(struct HINSTANCE__*), &int __cdecl FreeLibrary(struct HINSTANCE__*), struct wistd::integral_constant<unsig
00000033CECFFD18 00007FFA2BDF26AD 00007FFA2D187F31 30   System shcore.private: static unsigned long __cdecl <lambda_9844335fc14345151eefcc3593dd6895>::<lambda_invoker_cdecl>(void *)+11
00000033CECFFD48 00007FFA2D32AA68 00007FFA2BDF26AD 80   System kernel32.BaseThreadInitThunk+1D
00000033CECFFDC8 0000000000000000 00007FFA2D32AA68      User   ntdll.RtlUserThreadStart+28
```


Here is the code of `Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::DoWork` function:
```
__int64 __fastcall Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::DoWork(Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation *this)
{
  Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation *v1; // r15
  __int64 v2; // rdi
  __int64 v3; // rdx
  __int64 v4; // rcx
  int v5; // ebx
  char v6; // r13
  __int64 v7; // rbx
  __int64 v8; // rdi
  __int64 v9; // rsi
  void *v10; // rax
  __int64 v11; // rax
  char v12; // si
  const WCHAR *v13; // r8
  void *v14; // rdx
  wil::details *v15; // rbx
  char v16; // al
  char v17; // r14
  char v18; // r12
  const WCHAR *v19; // r9
  void *v20; // rdx
  wil::details *v21; // rbx
  wil::details *v22; // rsi
  char v23; // al
  char v24; // al
  void *v25; // rcx
  DWORD v26; // eax
  char v27; // al
  wil::details *v28; // rsi
  DWORD v29; // ebx
  void *v30; // rdx
  __int64 v31; // rcx
  char v32; // r12
  __int64 v33; // rdx
  __int64 v34; // r14
  signed int (__fastcall *v35)(__int64, _QWORD); // r13
  unsigned __int64 v36; // rbx
  void *v37; // rdx
  wil::details *v38; // rcx
  unsigned __int64 v39; // rax
  char *v40; // rcx
  signed int v42; // eax
  signed int v43; // eax
  DWORD v44; // er14
  void *v45; // rdx
  signed int v46; // eax
  void *v47; // rdx
  signed int v48; // eax
  signed int v49; // eax
  __int64 v50; // rbx
  signed int (__fastcall *v51)(__int64, __int64); // rsi
  __int64 v52; // rbx
  int v53; // eax
  __int64 v54; // rsi
  __int64 (__fastcall *v55)(__int64, struct HSTRING__ **); // rbx
  unsigned int v56; // eax
  __int64 v57; // rcx
  char *v58; // r8
  char *v59; // rcx
  int v60; // [rsp+20h] [rbp-E0h]
  __int64 *v61; // [rsp+28h] [rbp-D8h]
  int v62; // [rsp+40h] [rbp-C0h]
  int v63; // [rsp+44h] [rbp-BCh]
  char v64; // [rsp+48h] [rbp-B8h]
  __int64 v65; // [rsp+50h] [rbp-B0h]
  wil::details *v66; // [rsp+58h] [rbp-A8h]
  struct HSTRING__ *v67; // [rsp+60h] [rbp-A0h]
  struct HSTRING__ *v68; // [rsp+68h] [rbp-98h]
  ULONGLONG v69; // [rsp+70h] [rbp-90h]
  void *v70; // [rsp+78h] [rbp-88h]
  __int64 v71; // [rsp+80h] [rbp-80h]
  __int64 v72; // [rsp+88h] [rbp-78h]
  wil::details *v73; // [rsp+90h] [rbp-70h]
  __int64 v74; // [rsp+98h] [rbp-68h]
  ULONGLONG v75; // [rsp+A0h] [rbp-60h]
  char v76; // [rsp+A8h] [rbp-58h]
  __int128 v77; // [rsp+B0h] [rbp-50h]
  __int128 v78; // [rsp+C0h] [rbp-40h]
  char v79; // [rsp+D0h] [rbp-30h]
  __int128 v80; // [rsp+D8h] [rbp-28h]
  __int128 v81; // [rsp+E8h] [rbp-18h]
  __int64 v82; // [rsp+F8h] [rbp-8h]
  __int64 v83; // [rsp+118h] [rbp+18h]
  int *v84; // [rsp+138h] [rbp+38h]
  __int64 v85; // [rsp+140h] [rbp+40h]
  wil::details::in1diag3 *retaddr; // [rsp+178h] [rbp+78h]

  v1 = this;
  v63 = 0;
  v2 = 0i64;
  v71 = 0i64;
  v69 = GetTickCount64();
  *(_QWORD *)&v80 = &v75;
  *((_QWORD *)&v80 + 1) = v1;
  *(_QWORD *)&v81 = &v63;
  *((_QWORD *)&v81 + 1) = &v69;
  v77 = v80;
  v78 = v81;
  v79 = 1;
  v4 = *((_QWORD *)v1 + 1);
  if ( v4 )
  {
	*((_QWORD *)v1 + 1) = 0i64;
	(*(void (__fastcall **)(__int64, __int64))(*(_QWORD *)v4 + 16i64))(v4, v3);
  }
  v5 = Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::UpdateRequestWithAccountControlWebAccount(v1);
  v63 = v5;
  if ( v5 < 0 )
	goto LABEL_115;
  v5 = Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::ApplyConnectedAccountLogic(v1);
  v63 = v5;
  if ( v5 < 0 )
	goto LABEL_115;
  Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryExtension(v1, 0i64);
  v5 = Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::ValidateProviderAndAccountsMatch(v1);
  v63 = v5;
  if ( v5 < 0 )
	goto LABEL_115;
  if ( *((_BYTE *)v1 + 90) || *((_BYTE *)v1 + 40) )
  {
	v6 = 1;
	goto LABEL_18;
  }
  v6 = 0;
  v7 = *((_QWORD *)v1 + 7);
  v8 = *((_QWORD *)v1 + 3);
  v9 = *((_QWORD *)v1 + 2);
  v10 = operator new(0x38ui64);
  v70 = v10;
  v11 = WebRequestSemaphore::WebRequestSemaphore(v10, v9, v8, v7);
  v2 = v11;
  v71 = v11;
  v12 = 0;
  v13 = (const WCHAR *)(v11 + 8);
  if ( *(_QWORD *)(v11 + 24) )
  {
	if ( *(_QWORD *)(v11 + 32) >= 8ui64 )
	  v13 = *(const WCHAR **)v13;
	v15 = (wil::details *)OpenSemaphoreW(0x100002u, 0, v13);
	v66 = v15;
	if ( v15 )
	{
	  wil::unique_any_t<wil::semaphore_t<wil::details::unique_storage<wil::details::resource_policy<void *,void (*)(void *),&void wil::details::CloseHandle(void *),wistd::integral_constant<unsigned __int64,0>,void *,void *,0,std::nullptr_t>>,wil::err_exception_policy>>::swap(
		v2 + 40,
		&v66);
	  v12 = 1;
	  v15 = v66;
	  if ( v66 )
	  {
		v16 = 1;
		goto LABEL_14;
	  }
	}
	else if ( (unsigned int)dword_18010A000 > 3 )
	{
	  v42 = GetLastError();
	  if ( v42 > 0 )
		v42 = (unsigned __int16)v42 | 0x80070000;
	  v62 = v42;
	  v84 = &v62;
	  v85 = 4i64;
	  v61 = &v83;
	  v60 = 3;
	  tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (unsigned __int64)&unk_1800EE3EB, 0i64);
	}
	v16 = 0;
LABEL_14:
	if ( v16 )
	  wil::details::CloseHandle(v15, v14);
	if ( v12 )
	  WebRequestSemaphore::Wait((WebRequestSemaphore *)v2);
  }
LABEL_18:
  Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryCache(v1);
  if ( v6 )
	goto LABEL_40;
  if ( *(_BYTE *)(v2 + 48) )
	goto LABEL_40;
  v17 = 0;
  v18 = 0;
  v19 = (const WCHAR *)(v2 + 8);
  if ( !*(_QWORD *)(v2 + 24) )
	goto LABEL_40;
  if ( *(_QWORD *)(v2 + 32) >= 8ui64 )
	v19 = *(const WCHAR **)v19;
  v21 = (wil::details *)CreateSemaphoreW(0i64, 1, 1, v19);
  if ( !v21 )
  {
	if ( (unsigned int)dword_18010A000 > 3 )
	{
	  v43 = GetLastError();
	  if ( v43 > 0 )
		v43 = (unsigned __int16)v43 | 0x80070000;
	  v62 = v43;
	  v84 = &v62;
	  v85 = 4i64;
	  v61 = &v83;
	  v60 = 3;
	  tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (unsigned __int64)&unk_1800EE420, 0i64);
	}
	goto LABEL_31;
  }
  v22 = *(wil::details **)(v2 + 40);
  *(_QWORD *)(v2 + 40) = 0i64;
  if ( (char *)(v2 + 40) == &v76 )
  {
	v23 = 1;
  }
  else
  {
	*(_QWORD *)(v2 + 40) = v21;
	v21 = 0i64;
	v23 = 0;
  }
  if ( v23 )
  {
	v44 = GetLastError();
	wil::details::CloseHandle(v21, v45);
	SetLastError(v44);
  }
  v21 = v22;
  v17 = 1;
  if ( GetLastError() == 183 )
	v18 = 1;
  if ( !v22 )
  {
LABEL_31:
	v24 = 0;
	goto LABEL_32;
  }
  v24 = 1;
LABEL_32:
  if ( v24 )
	wil::details::CloseHandle(v21, v20);
  if ( v17 )
  {
	v25 = *(void **)(v2 + 40);
	if ( !v25 )
	  goto LABEL_38;
	v26 = WaitForSingleObject(v25, *(_DWORD *)v2);
	if ( v26 )
	{
	  if ( v26 == 258 )
	  {
		if ( (unsigned int)dword_18010A000 <= 3 )
		  goto LABEL_38;
		v62 = *(_DWORD *)v2;
		v84 = &v62;
		v85 = 4i64;
		v61 = &v83;
		v60 = 3;
		v47 = &unk_1800EE457;
	  }
	  else
	  {
		if ( v26 != -1 || (unsigned int)dword_18010A000 <= 3 )
		{
LABEL_38:
		  if ( v18 )
			Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryCache(v1);
		  goto LABEL_40;
		}
		v46 = GetLastError();
		if ( v46 > 0 )
		  v46 = (unsigned __int16)v46 | 0x80070000;
		v62 = v46;
		v84 = &v62;
		v85 = 4i64;
		v61 = &v83;
		v60 = 3;
		v47 = &unk_1800EE372;
	  }
	}
	else
	{
	  *(_BYTE *)(v2 + 48) = 1;
	  if ( (unsigned int)dword_18010A000 <= 5 )
		goto LABEL_38;
	  v61 = &v83;
	  v60 = 2;
	  v47 = &unk_1800EE49C;
	}
	tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (_DWORD)v47, 0i64);
	goto LABEL_38;
  }
LABEL_40:
  Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryExtension(v1, 1i64);
  Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TrySilent(v1);
  if ( !v6 )
  {
	v27 = *(_BYTE *)(v2 + 48);
	if ( v27 )
	{
	  if ( ReleaseSemaphore(*(HANDLE *)(v2 + 40), 1, 0i64) )
	  {
		*(_BYTE *)(v2 + 48) = 0;
		v27 = 0;
	  }
	  else
	  {
		if ( (unsigned int)dword_18010A000 > 3 )
		{
		  v48 = GetLastError();
		  if ( v48 > 0 )
			v48 = (unsigned __int16)v48 | 0x80070000;
		  v62 = v48;
		  v84 = &v62;
		  v85 = 4i64;
		  v61 = &v83;
		  v60 = 3;
		  tlgWriteTransfer_EventWriteTransfer(
			(unsigned __int64)&dword_18010A000,
			(unsigned __int64)&unk_1800EE339,
			0i64);
		}
		v27 = *(_BYTE *)(v2 + 48);
	  }
	}
	if ( v27 )
	{
	  if ( ReleaseSemaphore(*(HANDLE *)(v2 + 40), 1, 0i64) )
	  {
		*(_BYTE *)(v2 + 48) = 0;
	  }
	  else if ( (unsigned int)dword_18010A000 > 3 )
	  {
		v49 = GetLastError();
		if ( v49 > 0 )
		  v49 = (unsigned __int16)v49 | 0x80070000;
		v62 = v49;
		v84 = &v62;
		v85 = 4i64;
		v61 = &v83;
		v60 = 3;
		tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (unsigned __int64)&unk_1800EE339, 0i64);
	  }
	}
	v28 = *(wil::details **)(v2 + 40);
	if ( v28 != 0i64 )
	{
	  v29 = GetLastError();
	  wil::details::CloseHandle(v28, v30);
	  SetLastError(v29);
	}
	*(_QWORD *)(v2 + 40) = 0i64;
	*(_BYTE *)(v2 + 48) = 0;
  }
  Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryUi(v1);
  if ( *((_QWORD *)v1 + 1) )
  {
	v31 = *((_QWORD *)v1 + 2);
	v32 = 0;
	if ( v31 )
	{
	  v65 = 0i64;
	  (*(void (__fastcall **)(__int64, __int64 *))(*(_QWORD *)v31 + 80i64))(v31, &v65);
	  v64 = 0;
	  v34 = v65;
	  if ( v65 )
	  {
		v35 = *(signed int (__fastcall **)(__int64, _QWORD))(*(_QWORD *)v65 + 64i64);
		v36 = -1i64;
		do
		  ++v36;
		while ( aTelemetry[v36] );
		if ( v36 > 0xFFFFFFFF )
		{
		  LODWORD(v36) = -1;
		  RaiseException(0xC000000D, 1u, 0, 0i64);
		}
		WindowsCreateStringReference(L"telemetry", (unsigned int)v36, (char *)&v80 + 8, &v80, v60, v61);
		if ( v35(v34, v80) >= 0 )
		{
		  if ( v64 )
		  {
			v50 = v65;
			v51 = *(signed int (__fastcall **)(__int64, __int64))(*(_QWORD *)v65 + 48i64);
			Windows::Internal::StringReference::_ConstructorHelper(
			  (Windows::Internal::StringReference *)&v82,
			  L"telemetry");
			if ( v51(v50, v82) >= 0 )
			{
			  v66 = 0i64;
			  Windows::Internal::String::Initialize((Windows::Internal::String *)&v66, &v67);
			  Windows::Internal::StringReference::_ConstructorHelper(
				(Windows::Internal::StringReference *)&v83,
				L"MATS");
			  v62 = 0;
			  v52 = (__int64)v66;
			  WindowsCompareStringOrdinal(v83, v66, &v62);
			  v32 = 0;
			  if ( !v62 )
				v32 = 1;
			  if ( v52 )
				WindowsDeleteString(v52);
			}
		  }
		}
		v34 = v65;
	  }
	  if ( v34 )
	  {
		v65 = 0i64;
		(*(void (__fastcall **)(__int64, __int64))(*(_QWORD *)v34 + 16i64))(v34, v33);
	  }
	  if ( v32 )
	  {
		v53 = AddGtsResultToMatsTelemetry(
				*((struct Windows::Security::Authentication::Web::Core::IWebTokenRequestResult **)v1 + 1),
				(Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation *)((char *)v1 + 176),
				*((_BYTE *)v1 + 208));
		v63 = v53;
		if ( v53 < 0 )
		{
		  if ( (unsigned int)dword_18010A000 > 4 )
		  {
			v62 = v53;
			v84 = &v62;
			v85 = 4i64;
			v60 = 3;
			tlgWriteTransfer_EventWriteTransfer(
			  (unsigned __int64)&dword_18010A000,
			  (unsigned __int64)&unk_1800ECF8B,
			  0i64);
		  }
		  v63 = 0;
		}
	  }
	}
  }
  v5 = Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::ApplyAccountSwitchStatus(v1);
  v63 = v5;
  if ( v5 >= 0 )
  {
	Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::WriteTokenResponseCache(v1);
	v5 = *((_DWORD *)v1 + 16);
	v63 = v5;
	if ( v5 >= 0 )
	{
	  TraceResult(*((struct Windows::Security::Authentication::Web::Core::IWebTokenRequestResult **)v1 + 1));
	  v5 = v63;
	  goto LABEL_64;
	}
  }
LABEL_115:
  if ( v5 != -2147024809 )
  {
	if ( (unsigned int)dword_18010A000 > 5 )
	{
	  v62 = v5;
	  v84 = &v62;
	  v85 = 4i64;
	  v60 = 3;
	  tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (unsigned __int64)&unk_1800ECF4C, 0i64);
	  v5 = v63;
	}
	v66 = 0i64;
	v68 = 0i64;
	v62 = v5;
	Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v66);
	if ( (signed int)Microsoft::WRL::Details::MakeAndInitialize<Windows::Security::Authentication::Web::Core::CWebProviderError,Windows::Security::Authentication::Web::Core::IWebProviderError,unsigned long &,HSTRING__ * &>(
					   &v66,
					   &v62,
					   &v68) >= 0 )
	{
	  v67 = 0i64;
	  v54 = *((_QWORD *)v1 + 2);
	  if ( v54 )
	  {
		v55 = *(__int64 (__fastcall **)(__int64, struct HSTRING__ **))(*(_QWORD *)v54 + 48i64);
		Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v67);
		v56 = v55(v54, &v67);
		if ( (v56 & 0x80000000) != 0 )
		  wil::details::in1diag3::_Log_Hr(
			retaddr,
			(void *)0x970,
			(unsigned __int64)"onecore\\ds\\security\\tokenbroker\\api\\lib\\webtokenrequestresultoperation.cpp",
			(const char *)v56,
			v60);
	  }
	  v65 = 0i64;
	  v68 = v67;
	  v72 = 0i64;
	  v73 = v66;
	  v74 = 0i64;
	  v62 = 5;
	  v70 = 0i64;
	  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v65);
	  if ( (signed int)Microsoft::WRL::Details::MakeAndInitialize<Windows::Security::Authentication::Web::Core::CWebTokenRequestResult,Windows::Security::Authentication::Web::Core::IWebTokenRequestResult,std::nullptr_t,enum  Windows::Security::Authentication::Web::Core::WebTokenRequestStatus,std::nullptr_t,Windows::Security::Authentication::Web::Core::IWebProviderError *,std::nullptr_t,Windows::Security::Credentials::IWebAccountProvider *>(
						 (__int64)&v65,
						 (__int64)&v70,
						 (__int64)&v62) >= 0 )
	  {
		v57 = *((_QWORD *)v1 + 1);
		*((_QWORD *)v1 + 1) = v65;
		v65 = v57;
		v5 = 0;
	  }
	  else
	  {
		v5 = v63;
	  }
	  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v65);
	  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v67);
	}
	else
	{
	  v5 = v63;
	}
	Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v66);
  }
LABEL_64:
  v75 = GetTickCount64();
  Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::RecordResultAndCallerIdentity(
	v1,
	v63,
	v75 - v69);
  if ( v2 )
  {
	v38 = *(wil::details **)(v2 + 40);
	if ( v38 != 0i64 )
	  wil::details::CloseHandle(v38, v37);
	v39 = *(_QWORD *)(v2 + 32);
	if ( v39 >= 8 )
	{
	  v40 = *(char **)(v2 + 8);
	  if ( 2 * v39 + 2 >= 0x1000 )
	  {
		v58 = (char *)*((_QWORD *)v40 - 1);
		v59 = (char *)(v40 - v58);
		if ( (unsigned __int64)(v59 - 8) > 0x1F )
		{
		  _o__invalid_parameter_noinfo_noreturn(v59, 2 * v39 + 41);
		  JUMPOUT(*(_QWORD *)&byte_18002B89C);
		}
		v40 = v58;
	  }
	  operator delete(v40);
	}
	*(_QWORD *)(v2 + 24) = 0i64;
	*(_QWORD *)(v2 + 32) = 7i64;
	*(_WORD *)(v2 + 8) = 0;
	operator delete((void *)v2);
  }
  return (unsigned int)v5;
}
```

It can be sum up with these calls (to be clear the module is `C:\Windows\SystemApps\Microsoft.AAD.BrokerPlugin_cw5n1h2txyewy\AAD.core.dll`):
1. Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryCache
1. indows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryExtension
1. Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TrySilent
1. Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryUi
1. Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::WriteTokenResponseCache

Basically find and access_token from one the possible location where they are stored and then write it down in the cache.

Ok but what if we need to get a access_token from a refresh_token in an active way. From my understanding it's the `Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TrySilent` function job. It will ask a third party helper to retrieve this access_token.


The TrySilent code:
```
void __fastcall Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TrySilent(Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation *this)
{
  Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation *v1; // rsi
  unsigned int v2; // eax
  void *v3; // rdx
  char v4; // cl
  char v5; // bl
  int v6; // ecx
  __int64 v7; // rdi
  __int64 (__fastcall *v8)(__int64, int *); // rbx
  signed int v9; // ebx
  int v10; // eax
  struct IUnknown *v11; // rdx
  struct Windows::Foundation::Collections::IPropertySet *v12; // r15
  void **v13; // r9
  int v14; // eax
  __int64 v15; // rdi
  __int64 (__fastcall *v16)(__int64, int *); // rbx
  signed int v17; // eax
  unsigned int v18; // er12
  __int64 v19; // rbx
  __int64 (__fastcall *v20)(__int64, _QWORD); // rdi
  __int64 *v21; // [rsp+20h] [rbp-89h]
  int v22; // [rsp+64h] [rbp-45h]
  int v23[2]; // [rsp+68h] [rbp-41h]
  __int64 v24; // [rsp+70h] [rbp-39h]
  unsigned int v25[2]; // [rsp+78h] [rbp-31h]
  struct Windows::Foundation::Collections::IPropertySet *v26; // [rsp+80h] [rbp-29h]
  __int64 v27; // [rsp+88h] [rbp-21h]
  __int64 v28; // [rsp+90h] [rbp-19h]
  __int64 v29; // [rsp+98h] [rbp-11h]
  __int128 v30; // [rsp+A0h] [rbp-9h]
  __int128 v31; // [rsp+B0h] [rbp+7h]
  int *v32; // [rsp+C0h] [rbp+17h]
  __int64 v33; // [rsp+C8h] [rbp+1Fh]
  wil::details::in1diag3 *retaddr; // [rsp+108h] [rbp+5Fh]

  v1 = this;
  v2 = dword_18010A000;
  if ( (unsigned int)dword_18010A000 > 4 )
  {
	LODWORD(v21) = 2;
	tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (unsigned __int64)&unk_1800ED4A7, 0i64);
	v2 = dword_18010A000;
  }
  if ( *((_QWORD *)v1 + 1) )
  {
	if ( v2 <= 5 )
	  return;
	v3 = &unk_1800ED364;
	goto LABEL_7;
  }
  if ( *((_DWORD *)v1 + 16) >= 0 )
  {
	v4 = *((_BYTE *)v1 + 40);
	if ( *((_BYTE *)v1 + 32) )
	{
	  if ( !v4
		|| (v5 = 1,
			Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::IsAccountHintsPresent(v1)) )
	  {
		v5 = 0;
	  }
	  if ( DisableBgInRequestTokenEnabled() || *((_BYTE *)v1 + 90) || v5 )
		return;
LABEL_36:
	  v2 = dword_18010A000;
LABEL_37:
	  if ( v2 > 4 )
	  {
		LODWORD(v21) = 2;
		tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (unsigned __int64)&unk_1800ED2CF, 0i64);
	  }
	  v26 = 0i64;
	  v10 = Windows::Internal::Security::Authentication::TokenBroker::SerializeWebTokenRequsetResultOperationParamsToValueSet(
			  *((_QWORD *)v1 + 2),
			  *((_QWORD *)v1 + 3),
			  &v26);
	  v9 = v10;
	  v12 = v26;
	  if ( v10 >= 0 )
	  {
		v9 = Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::InitializeTokenBrokerInternal(v1);
		if ( v9 >= 0 )
		{
		  *(_QWORD *)v25 = 0i64;
		  if ( !*((_BYTE *)v1 + 94) )
		  {
			v14 = Windows::Internal::Security::Authentication::TokenBroker::DuplicateCurrentProcessHandleForServerProcess(
					*((Windows::Internal::Security::Authentication::TokenBroker **)v1 + 9),
					v11,
					(unsigned __int64)v25,
					v13);
			if ( (unsigned int)dword_18010A000 > 5 )
			{
			  v27 = *(_QWORD *)v25;
			  v22 = v14;
			  v21 = (__int64 *)&v22;
			  _tlgWriteTemplate<long (_tlgProvider_t const *,void const *,_GUID const *,_GUID const *,unsigned int,_EVENT_DATA_DESCRIPTOR *),&long _tlgWriteTransfer_EventWriteTransfer(_tlgProvider_t const *,void const *,_GUID const *,_GUID const *,unsigned int,_EVENT_DATA_DESCRIPTOR *),_GUID const *,_GUID const *>::Write<_tlgWrapperByVal<4>,_tlgWrapperByVal<8>>(
				*(__int64 *)v25,
				(__int64)&unk_1800ED229);
			}
		  }
		  *(_QWORD *)v23 = 0i64;
		  v15 = *((_QWORD *)v1 + 2);
		  v16 = *(__int64 (__fastcall **)(__int64, int *))(*(_QWORD *)v15 + 48i64);
		  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(v23);
		  v9 = v16(v15, v23);
		  if ( v9 >= 0 )
		  {
			_mm_storeu_si128((__m128i *)&v30, (__m128i)0i64);
			_mm_storeu_si128((__m128i *)&v31, (__m128i)0i64);
			LODWORD(v32) = 0;
			BYTE4(v32) = 1;
			v9 = Windows::Internal::Security::CPropertiesSerializer::InitializeFromPropertySet(
				   (Windows::Internal::Security::CPropertiesSerializer *)&v30,
				   v12);
			if ( v9 >= 0 )
			{
			  v17 = Windows::Internal::Security::CPropertiesSerializer::Serialize((Windows::Internal::Security::CPropertiesSerializer *)&v30);
			  v9 = v17;
			  v18 = v17 < 0 ? v22 : (_DWORD)v32;
			  if ( v17 >= 0 )
			  {
				v24 = 0i64;
				Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v24);
				v9 = Windows::Internal::Security::Authentication::TokenBroker::ConvertAndSetProxyT<Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics8>(
					   *((_QWORD *)v1 + 9),
					   &v24);
				if ( v9 >= 0 )
				{
				  v19 = v24;
				  v20 = *(__int64 (__fastcall **)(__int64, _QWORD))(*(_QWORD *)v24 + 48i64);
				  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease((char *)v1 + 8);
				  LODWORD(v21) = v23[0];
				  v9 = v20(v19, v18);
				  if ( v9 >= 0 )
				  {
					*((_BYTE *)v1 + 128) = 0;
					*((_BYTE *)v1 + 91) = 1;
				  }
				}
				Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v24);
			  }
			}
			Windows::Internal::Security::CPropertiesSerializer::~CPropertiesSerializer((Windows::Internal::Security::CPropertiesSerializer *)&v30);
		  }
		  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(v23);
		}
	  }
	  else if ( (unsigned int)dword_18010A000 > 2 )
	  {
		v22 = v10;
		v32 = &v22;
		v33 = 4i64;
		LODWORD(v21) = 3;
		tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (unsigned __int64)&unk_1800ED27A, 0i64);
	  }
	  if ( v12 )
	  {
		v26 = 0i64;
		(*(void (__fastcall **)(struct Windows::Foundation::Collections::IPropertySet *, struct IUnknown *))(*(_QWORD *)v12 + 16i64))(
		  v12,
		  v11);
	  }
	  if ( v9 >= 0 )
		goto LABEL_62;
	  goto LABEL_61;
	}
	if ( v4 )
	{
	  if ( !Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::IsAccountHintsPresent(v1) )
	  {
		if ( (unsigned int)dword_18010A000 > 3 && (unsigned __int8)tlgKeywordOn(&dword_18010A000, 0x400000000000i64) )
		{
		  LODWORD(v21) = 2;
		  tlgWriteTransfer_EventWriteTransfer(v6, (unsigned __int64)&unk_1800ED3F4, 0i64);
		}
		*(_QWORD *)v23 = 0i64;
		v7 = *((_QWORD *)v1 + 2);
		v8 = *(__int64 (__fastcall **)(__int64, int *))(*(_QWORD *)v7 + 48i64);
		Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(v23);
		v9 = v8(v7, v23);
		if ( v9 >= 0 )
		{
		  v24 = 0i64;
		  v26 = *(struct Windows::Foundation::Collections::IPropertySet **)v23;
		  *(_QWORD *)v25 = 0i64;
		  v28 = 0i64;
		  v29 = 0i64;
		  v22 = 3;
		  v27 = 0i64;
		  v21 = &v28;
		  v9 = Microsoft::WRL::Details::MakeAndInitialize<Windows::Security::Authentication::Web::Core::CWebTokenRequestResult,Windows::Security::Authentication::Web::Core::CWebTokenRequestResult,std::nullptr_t,enum  Windows::Security::Authentication::Web::Core::WebTokenRequestStatus,std::nullptr_t,std::nullptr_t,std::nullptr_t,Windows::Security::Credentials::IWebAccountProvider *>(
				 &v24,
				 &v27,
				 &v22,
				 &v29);
		  if ( v9 >= 0 )
		  {
			v9 = Microsoft::WRL::ComPtr<Windows::Security::Authentication::Web::Core::CWebTokenRequestResult>::As<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>(
				   &v24,
				   (char *)v1 + 8);
			if ( v9 >= 0 )
			{
			  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v24);
			  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(v23);
			  return;
			}
		  }
		  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v24);
		}
		Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(v23);
LABEL_35:
		if ( v9 < 0 )
		{
LABEL_61:
		  wil::details::in1diag3::_Log_Hr(
			retaddr,
			(void *)0x760,
			(unsigned __int64)"onecore\\ds\\security\\tokenbroker\\api\\lib\\webtokenrequestresultoperation.cpp",
			(const char *)(unsigned int)v9,
			(int)v21);
LABEL_62:
		  *((_DWORD *)v1 + 16) = v9;
		  return;
		}
		goto LABEL_36;
	  }
	  v2 = dword_18010A000;
	}
	if ( !*((_BYTE *)v1 + 90) )
	  goto LABEL_37;
	if ( v2 > 2 )
	{
	  LODWORD(v21) = 2;
	  tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (unsigned __int64)&unk_1800ED3AA, 0i64);
	}
	v9 = -2147024809;
	TryOriginateError(-2147024809, 0x3F3u);
	goto LABEL_35;
  }
  if ( v2 > 3 )
  {
	v22 = *((_DWORD *)v1 + 16);
	v32 = &v22;
	v33 = 4i64;
	v3 = &unk_1800ED316;
LABEL_7:
	tlgWriteTransfer_EventWriteTransfer((unsigned __int64)&dword_18010A000, (_DWORD)v3, 0i64);
  }
	}
```

`Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::InitializeTokenBrokerInternal` is calling `Windows::Internal::Security::Authentication::TokenBroker::CreateTokenBrokerInternalStatics`
```
__int64 __fastcall Windows::Internal::Security::Authentication::TokenBroker::CreateTokenBrokerInternalStatics(Windows::Internal::Security::Authentication::TokenBroker *this, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics **a2)
{
  Windows::Internal::Security::Authentication::TokenBroker *v2; // rdi
  __int64 v4; // rbx
  struct IUnknown *v5; // rdx
  int v6; // ebx
  int v7; // eax
  Windows::Internal::Security::Authentication::TokenBroker *v8; // rcx
  Windows::Internal::Security::Authentication::TokenBroker *v9; // [rsp+20h] [rbp-50h]
  int v10; // [rsp+28h] [rbp-48h]
  int *v11; // [rsp+30h] [rbp-40h]
  char v12; // [rsp+38h] [rbp-38h]
  __int64 v13; // [rsp+40h] [rbp-30h]
  wil::details::in1diag3 *retaddr; // [rsp+78h] [rbp+8h]

  v10 = 0;
  v2 = this;
  if ( !this )
	return 2147942487i64;
  v9 = 0i64;
  v11 = &v10;
  Windows::Internal::StringReference::StringReference(
	(Windows::Internal::StringReference *)&v13,
	(const unsigned __int16 (*)[65])L"Windows.Internal.Security.Authentication.Web.TokenBrokerInternal");
  v4 = v13;
  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v9);
  v6 = RoGetActivationFactory(v4, &GUID_07650a66_66ea_489d_aa90_0dabc75f3567, &v9);
  if ( v6 >= 0 )
  {
	v7 = Windows::Internal::Security::Authentication::TokenBroker::SetInterfaceSecurity(v9, v5);
	v10 = v7;
	v6 = v7;
	if ( v7 >= 0 )
	{
	  v8 = v9;
	  v9 = 0i64;
	  *(_QWORD *)v2 = v8;
	}
	else
	{
	  wil::details::in1diag3::Return_Hr(
		retaddr,
		(void *)0x169,
		(unsigned __int64)"onecore\\ds\\security\\tokenbroker\\inc\\tbint.h",
		(const char *)(unsigned int)v7,
		(int)v9);
	}
  }
  Microsoft::WRL::ComPtr<Windows::Foundation::Collections::IIterator<Windows::Security::Credentials::WebAccount *>>::InternalRelease(&v9);
  v12 = 0;
  _lambda_03e79a9a6666a266fcbb7c15b32b9681_::operator()(&v11);
  return (unsigned int)v6;
}
```
The important function here is RoGetActivationFactory where and WINRT object is instanciated (yay).

The ACID name is "Windows.Internal.Security.Authentication.Web.TokenBrokerInternal"
The interface is 07650A66-66EA-489D-AA90-0DABC75F3567 Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics

![image](https://github.com/bl4me/token/assets/69395474/3a983936-116f-4c62-baa1-5def97a9e227)


The proxy DLL is `C:\Windows\System32\OneCoreCommonProxyStub.dll`

![image](https://github.com/bl4me/token/assets/69395474/4e167909-d2f8-4ad7-835d-709d57ac6855)

If we load it with "Open proxy DLL" in [Oleview .NET](https://github.com/tyranid/oleviewdotnet) we can retrieve the interface definitions:

![image](https://github.com/bl4me/token/assets/69395474/9f02593a-82e8-4535-8431-040428fe28db)

Note for later, in `c:\windows\system32\TokenBroker.dll`
```
.rdata:0000000180113B28 const Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::`vftable'{for `Microsoft::WRL::Details::Selector<struct Microsoft::WRL::Details::ImplementsHelper<struct Microsoft::WRL::RuntimeClassFlags<1>, 1, struct Microsoft::WRL::Details::ImplementsMarker<struct Microsoft::WRL::Implements<struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics2, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics3, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics4, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics5, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics6, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics7, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics8, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics9, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics10, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerProviderInternal, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStaticsForSurfaceHub, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalContractBrokerHelper>>>, struct Microsoft::WRL::Details::ImplementsHelper<struct Microsoft::WRL::RuntimeClassFlags<1>, 1, struct Microsoft::WRL::Details::ImplementsMarker<class Microsoft::WRL::FtmBase>, struct Microsoft::WRL::Implements<struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics2, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics3, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics4, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics5, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics6, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics7, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics8, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics9, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics10, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerProviderInternal, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStaticsForSurfaceHub, struct Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalContractBrokerHelper>>>'} dq offset [thunk]:Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::QueryInterface`adjustor{40}' (_GUID const &,void * *)
.rdata:0000000180113B28                                         ; DATA XREF: Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::CTokenBrokerInternalFactory(void)+23↑o
.rdata:0000000180113B30                 dq offset [thunk]:Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::AddRef`adjustor{40}' (void)
.rdata:0000000180113B38                 dq offset [thunk]:Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::Release`adjustor{40}' (void)
.rdata:0000000180113B40                 dq offset [thunk]:Microsoft::WRL::Details::RuntimeClassImpl<Microsoft::WRL::RuntimeClassFlags<13>,0,1,0,IActivationFactory,Microsoft::WRL::Implements<Microsoft::WRL::FtmBase,Microsoft::WRL::Implements<Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics2,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics3,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics4,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics5,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics6,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics7,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics8,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics9,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics10,Windows::Internal::Security::Authentication::Web::ITokenBrokerProviderInternal,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStaticsForSurfaceHub,Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalContractBrokerHelper>>,Microsoft::WRL::Details::Nil,Microsoft::WRL::Details::Nil,Microsoft::WRL::Details::Nil>::GetIids`adjustor{40}' (ulong *,_GUID * *)
.rdata:0000000180113B48                 dq offset [thunk]:Windows::Internal::Security::Authentication::Web::CWamProviderUtilities::GetRuntimeClassName`adjustor{40}' (HSTRING__ * *)
.rdata:0000000180113B50                 dq offset [thunk]:Windows::Internal::Security::Authentication::Web::CWamObjectStoreManager::GetTrustLevel`adjustor{40}' (TrustLevel *)
.rdata:0000000180113B58                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetTokenSilently(ulong,uchar *,unsigned __int64,Windows::Security::Credentials::IWebAccountProvider *,Windows::Security::Authentication::Web::Core::IWebTokenRequestResult * *)
.rdata:0000000180113B60                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetSecureInputParameters(_GUID,HSTRING__ * *,HSTRING__ * *,unsigned __int64 *)
.rdata:0000000180113B68                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::ReportBackgroundCompletion(_GUID)
.rdata:0000000180113B70                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::FindAccount(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ *,Windows::Security::Credentials::IWebAccount * *)
.rdata:0000000180113B78                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::FindAccountForApp(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ *,HSTRING__ *,Windows::Security::Credentials::IWebAccount * *)
.rdata:0000000180113B80                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::FindAccountForProvider(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ *,HSTRING__ *,Windows::Security::Credentials::IWebAccount * *)
.rdata:0000000180113B88                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::FindAllAccountsAsync(Windows::Foundation::IAsyncOperation<Windows::Foundation::Collections::IVectorView<Windows::Security::Credentials::WebAccount *> *> * *)
.rdata:0000000180113B90                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::FindAllAccountProvidersAsync(Windows::Foundation::IAsyncOperation<Windows::Foundation::Collections::IVectorView<Windows::Security::Credentials::WebAccountProvider *> *> * *)
.rdata:0000000180113B98                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::InvokePluginToManageAccountAsync(Windows::Security::Credentials::IWebAccount *,Windows::Foundation::IAsyncAction * *)
.rdata:0000000180113BA0                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::DeleteAccountAsync(Windows::Security::Credentials::IWebAccount *,Windows::Foundation::IAsyncAction * *)
.rdata:0000000180113BA8                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::InvokePluginToAddAccountAsync(Windows::Security::Credentials::IWebAccountProvider *,Windows::Foundation::IAsyncAction * *)
.rdata:0000000180113BB0                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::SetAccountProvider(Windows::Security::Credentials::IWebAccount *,Windows::Security::Credentials::IWebAccountProvider *)
.rdata:0000000180113BB8                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::ConvertPluginPFNToPluginId(HSTRING__ *,HSTRING__ * *)
.rdata:0000000180113BC0                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::ConvertPluginIdToPluginPFN(HSTRING__ *,HSTRING__ * *)
.rdata:0000000180113BC8                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetPluginPFN(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ * *)
.rdata:0000000180113BD0                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::ConvertApplicationSidToPFN(HSTRING__ *,HSTRING__ * *)
.rdata:0000000180113BD8                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::ConvertPluginUriToPluginId(HSTRING__ *,HSTRING__ * *)
.rdata:0000000180113BE0                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetDefaultWebAccountProvider(HSTRING__ *,HSTRING__ *,HSTRING__ *,Windows::Security::Credentials::IWebAccountProvider * *)
.rdata:0000000180113BE8                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetWebAccountProviderFromIdAndAuthority(HSTRING__ *,HSTRING__ *,unsigned __int64,Windows::Security::Credentials::IWebAccountProvider * *)
.rdata:0000000180113BF0                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::NotifyAccountAdded(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ *)
.rdata:0000000180113BF8                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::NotifyAccountChanged(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ *)
.rdata:0000000180113C00                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::NotifyAccountDeleted(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ *)
.rdata:0000000180113C08                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::NotifyAccountDeletePending(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ *)
.rdata:0000000180113C10                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetDefaultSignInAccountAsync(Windows::Foundation::IAsyncOperation<Windows::Internal::Security::Authentication::Web::GetDefaultSignInAccountResult *> * *)
.rdata:0000000180113C18                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::SetDefaultSignInAccountAsync(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ *,Windows::Foundation::IAsyncAction * *)
.rdata:0000000180113C20                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::ClearDefaultSignInAccountAsync(Windows::Foundation::IAsyncAction * *)
.rdata:0000000180113C28                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::InvokePluginToGetSignInAccount(Windows::Security::Credentials::IWebAccountProvider *,Windows::Security::Credentials::IWebAccount * *)
.rdata:0000000180113C30                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetWebAccountProviderGuid(Windows::Security::Credentials::IWebAccountProvider *,_GUID *)
.rdata:0000000180113C38                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::PushCookiesAsync(Windows::Foundation::IUriRuntimeClass *,Windows::Foundation::Collections::IVectorView<Windows::Web::Http::HttpCookie *> *,Windows::Foundation::IAsyncAction * *)
.rdata:0000000180113C40                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetCookiesSilently(Windows::Foundation::Collections::IPropertySet *,Windows::Security::Credentials::IWebAccountProvider *,Windows::Foundation::Collections::IPropertySet * *)
.rdata:0000000180113C48                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::RequestTokenAsync(Windows::Security::Authentication::Web::Core::IWebTokenRequest *,Windows::Foundation::Collections::IVectorView<Windows::Security::Credentials::WebAccount *> *,uint,Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *> * *)
.rdata:0000000180113C50                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetTokenSilentlyAndPrimeSSO(ulong,uchar *,unsigned __int64,Windows::Security::Credentials::IWebAccountProvider *,Windows::Security::Authentication::Web::Core::IWebTokenRequestResult * *)
.rdata:0000000180113C58                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetAccountPicture(Windows::Security::Credentials::IWebAccountProvider *,HSTRING__ *,Windows::Security::Credentials::WebAccountPictureSize,Windows::Storage::Streams::IRandomAccessStream * *)
.rdata:0000000180113C60                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetAccountProviderPicture(Windows::Security::Credentials::IWebAccountProvider *,Windows::Storage::Streams::IRandomAccessStream * *)
.rdata:0000000180113C68                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetWebAccountProviderFromSsoUri(Windows::Foundation::IUriRuntimeClass *,Windows::Security::Credentials::IWebAccountProvider * *)
.rdata:0000000180113C70                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::SignOutAccountFromCaller(Windows::Security::Credentials::IWebAccount *,HSTRING__ *,unsigned __int64)
.rdata:0000000180113C78                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::CreateResultForExtension(Windows::Foundation::Collections::IVectorView<Windows::Security::Authentication::Web::Core::WebTokenResponse *> *,Windows::Security::Authentication::Web::Core::WebTokenRequestStatus,Windows::Storage::Streams::IBuffer *,Windows::Security::Authentication::Web::Core::IWebProviderError *,HSTRING__ *,Windows::Security::Authentication::Web::Core::IWebTokenRequestResult * *)
.rdata:0000000180113C80                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::IsShowProviderInSelectionUi(Windows::Security::Credentials::IWebAccountProvider *,Windows::Security::Credentials::IWebAccountProvider *,uchar *)
.rdata:0000000180113C88                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::CompareAccounts(Windows::Security::Credentials::IWebAccount *,HSTRING__ *,Windows::Security::Credentials::IWebAccount *,HSTRING__ *,uchar *)
.rdata:0000000180113C90                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetApplicationTokenBindingPublicKey(unsigned __int64,Windows::Security::Authentication::Web::TokenBindingKeyType,Windows::Foundation::IUriRuntimeClass *,Windows::Foundation::IUriRuntimeClass *,Windows::Security::Authentication::Web::TokenBindingKeyType *,Windows::Storage::Streams::IBuffer * *)
.rdata:0000000180113C98                 dq offset Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetApplicationTokenBindingPublicKeyId(unsigned __int64,Windows::Security::Authentication::Web::TokenBindingKeyType,Windows::Foundation::IUriRuntimeClass *,Windows::Foundation::IUriRuntimeClass *,Windows::Security::Authentication::Web::TokenBindingKeyType *,Windows::Storage::Streams::IBuffer * *)
```


1. Proc6 is Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetTokenSilently
2. Proc7 is Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetSecureInputParameters
3. Proc8 is Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::ReportBackgroundCompletion
...



# Debugging BackgroundTaskHost

Actually the task `"C:\WINDOWS\system32\BackgroundTaskHost.exe" -ServerName:BackgroundTaskHost.WebAccountProvider` is an elusive process. It's UWP background task (see msdn) created only when needed. It stays up online a few seconds. For information it is starded by the RPCSS svchost.exe process, from this stack:
```
"Frame","Module","Location","Address","Path"
"0","ntoskrnl.exe","PspCallProcessNotifyRoutines + 0x213","0xfffff8004b4289af","C:\WINDOWS\system32\ntoskrnl.exe"
"1","ntoskrnl.exe","PspInsertThread + 0x68e","0xfffff8004b4875ee","C:\WINDOWS\system32\ntoskrnl.exe"
"2","ntoskrnl.exe","NtCreateUserProcess + 0xde0","0xfffff8004b491850","C:\WINDOWS\system32\ntoskrnl.exe"
"3","ntoskrnl.exe","KiSystemServiceCopyEnd + 0x25","0xfffff8004b20f8f5","C:\WINDOWS\system32\ntoskrnl.exe"
"4","ntdll.dll","NtCreateUserProcess + 0x14","0x7ff8f9cae8f4","C:\WINDOWS\SYSTEM32\ntdll.dll"
"5","KERNELBASE.dll","CreateProcessInternalW + 0xfe3","0x7ff8f768b3d3","C:\WINDOWS\System32\KERNELBASE.dll"
"6","KERNELBASE.dll","CreateProcessAsUserW + 0x63","0x7ff8f7688963","C:\WINDOWS\System32\KERNELBASE.dll"
"7","KERNEL32.DLL","CreateProcessAsUserWStub + 0x60","0x7ff8f8cce2a0","C:\WINDOWS\System32\KERNEL32.DLL"
"8","rpcss.dll","CClassData::PrivilegedLaunchRunAsServer + 0x175d","0x7ff8f4ce179d","c:\windows\system32\rpcss.dll"
"9","rpcss.dll","<lambda_2379da3f5547109f9eced0bc45a3b8ab>::operator() + 0x1e4","0x7ff8f4cda3d0","c:\windows\system32\rpcss.dll"
"10","rpcss.dll","_LaunchWinRTRunAsServer + 0x142","0x7ff8f4cd9e62","c:\windows\system32\rpcss.dll"
"11","RPCRT4.dll","Invoke + 0x73","0x7ff8f995b4b3","C:\WINDOWS\System32\RPCRT4.dll"
"12","RPCRT4.dll","NdrStubCall2Heap + 0x342","0x7ff8f995a282","C:\WINDOWS\System32\RPCRT4.dll"
"13","RPCRT4.dll","NdrStubCall2 + 0x3a","0x7ff8f98fe1ca","C:\WINDOWS\System32\RPCRT4.dll"
"14","RPCRT4.dll","NdrServerCall2 + 0x1a","0x7ff8f993dfda","C:\WINDOWS\System32\RPCRT4.dll"
"15","RPCRT4.dll","DispatchToStubInCNoAvrf + 0x18","0x7ff8f9939188","C:\WINDOWS\System32\RPCRT4.dll"
"16","RPCRT4.dll","RPC_INTERFACE::DispatchToStubWorker + 0x1a6","0x7ff8f991a3a6","C:\WINDOWS\System32\RPCRT4.dll"
"17","RPCRT4.dll","RPC_INTERFACE::DispatchToStub + 0xf8","0x7ff8f9919cf8","C:\WINDOWS\System32\RPCRT4.dll"
"18","RPCRT4.dll","LRPC_SCALL::DispatchRequest + 0x31f","0x7ff8f99274bf","C:\WINDOWS\System32\RPCRT4.dll"
"19","RPCRT4.dll","LRPC_SCALL::HandleRequest + 0x7f8","0x7ff8f99268c8","C:\WINDOWS\System32\RPCRT4.dll"
"20","RPCRT4.dll","LRPC_ADDRESS::HandleRequest + 0x341","0x7ff8f9925eb1","C:\WINDOWS\System32\RPCRT4.dll"
"21","RPCRT4.dll","LRPC_ADDRESS::ProcessIO + 0x89e","0x7ff8f992591e","C:\WINDOWS\System32\RPCRT4.dll"
"22","RPCRT4.dll","LrpcIoComplete + 0xc2","0x7ff8f992a032","C:\WINDOWS\System32\RPCRT4.dll"
"23","ntdll.dll","TppAlpcpExecuteCallback + 0x260","0x7ff8f9c30330","C:\WINDOWS\SYSTEM32\ntdll.dll"
"24","ntdll.dll","TppWorkerThread + 0x456","0x7ff8f9c62f86","C:\WINDOWS\SYSTEM32\ntdll.dll"
"25","KERNEL32.DLL","BaseThreadInitThunk + 0x14","0x7ff8f8cc7614","C:\WINDOWS\System32\KERNEL32.DLL"
"26","ntdll.dll","RtlUserThreadStart + 0x21","0x7ff8f9c626b1","C:\WINDOWS\SYSTEM32\ntdll.dll"
```

To debug this process i suggest this method:
1. Start winword.exe. I decided to start it with x32dbg.exe and set a breakpoint on the .*TrySilent function.
2. Have Burp ready to intercept requests on login.microsoftonline.com
3. When Burp blocks the "nonce" request it means the runtimebroker.exe has been started, quickly attach to it with DbgX.Shell.exe (Windbg Preview), setup your breakpoints, resume it and then forward the HTTP request.
3.1 The HTTP timeout used by runtimeborker and its HTPP lib is quite slow, so again, be fast!


Now the real question is, how the sent token is actually signed. The header is
```
$ echo -n eyJrZGZfdmVyIjoyLCJjdHgiOiJqSXNSWEtmeFhBbkpURTZESVF2enhwdXV0R0x2V0JwZyIsImFsZyI6IkhTMjU2In0= | base64 -d
{"kdf_ver":2,"ctx":"jIsRXKfxXAnJTE6DIQvzxpuutGLvWBpg","alg":"HS256"
```

HS256 means it's HMAC-SHA256. So where does the key come from and how AAD knows it too?
Well lets dive into aad.core.dll


```
bm aAD_Core!CryptUtil::SHA256
bm AAD_Core!StringUtility::Base64Decode
bm AAD_Core!CryptUtil::GenerateRandom
bm aAD_Core!NgcHelper::SignWithSymmetricPopKey

(4ec.2a5c): Break instruction exception - code 80000003 (first chance)
ntdll!DbgBreakPoint:
00007ff8`f9cb0b10 cc              int     3
0:017> bm aAD_Core!CryptUtil::SHA256
  0: 00007ff8`b30c0b90 @!"AAD_Core!CryptUtil::SHA256"
0:017> bm AAD_Core!StringUtility::Base64Decode
  1: 00007ff8`b2f116c0 @!"AAD_Core!StringUtility::Base64Decode"
0:017> bm AAD_Core!CryptUtil::GenerateRandom
  2: 00007ff8`b30c0a00 @!"AAD_Core!CryptUtil::GenerateRandom"
0:017> bm aAD_Core!NgcHelper::SignWithSymmetricPopKey
  3: 00007ff8`b30d7460 @!"AAD_Core!NgcHelper::SignWithSymmetricPopKey"
0:017> g
ModLoad: 00007ff8`e1730000 00007ff8`e17af000   C:\Windows\System32\OneCoreCommonProxyStub.dll
Breakpoint 2 hit
AAD_Core!CryptUtil::GenerateRandom:
00007ff8`b30c0a00 488bc4          mov     rax,rsp
0:009> r
rax=0000000000000001 rbx=000002555ff18180 rcx=000002555ff1b620
rdx=000000c888bfe200 rsi=fffffffffff520e8 rdi=0000025562280e88
rip=00007ff8b30c0a00 rsp=000000c888bfdf48 rbp=000000c888bfe050
 r8=0000000000000000  r9=000002555ff1b620 r10=00000fff165de232
r11=000000c888bfded0 r12=00007ff8b3182b80 r13=0000000000000001
r14=ffffffffffffffff r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
AAD_Core!CryptUtil::GenerateRandom:
00007ff8`b30c0a00 488bc4          mov     rax,rsp
0:009> dq @rdx
000000c8`88bfe200  00000000`00000000 00000000`00000000
000000c8`88bfe210  00000000`00000000 00007ff8`b328def0
000000c8`88bfe220  00000000`00000001 00000255`5ff1b4a0
000000c8`88bfe230  00000000`00000002 00000255`5ff10df0
000000c8`88bfe240  00000255`5ff115e6 00000255`5ff115e6
000000c8`88bfe250  00000000`00000000 00000000`00000000
000000c8`88bfe260  00000000`00000000 00000000`00000000
000000c8`88bfe270  00000000`00000000 00000000`00000000
0:009> gu
AAD_Core!JwsHelper::CreateJWS+0x70f:
00007ff8`b3078d0f e8bc84e7ff      call    AAD_Core!ATL::CAtlStringMgr::GetInstance (00007ff8`b2ef11d0)
0:009> db 000000c8`88bfe200 
000000c8`88bfe200  c0 81 f1 5f 55 02 00 00-d8 81 f1 5f 55 02 00 00  ..._U......_U...
000000c8`88bfe210  d8 81 f1 5f 55 02 00 00-f0 de 28 b3 f8 7f 00 00  ..._U.....(.....
000000c8`88bfe220  01 00 00 00 00 00 00 00-a0 b4 f1 5f 55 02 00 00  ..........._U...
000000c8`88bfe230  02 00 00 00 00 00 00 00-f0 0d f1 5f 55 02 00 00  ..........._U...
000000c8`88bfe240  e6 15 f1 5f 55 02 00 00-e6 15 f1 5f 55 02 00 00  ..._U......_U...
000000c8`88bfe250  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
000000c8`88bfe260  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
000000c8`88bfe270  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
0:009> g
Breakpoint 0 hit
AAD_Core!CryptUtil::SHA256:
00007ff8`b30c0b90 488bc4          mov     rax,rsp
0:009> db @rcx l @rdx
00000255`5ff11600  23 cd 7d 9b 37 58 4f d8-94 14 ea 32 dc 11 61 87  #.}.7XO....2..a.
00000255`5ff11610  64 5c e5 f2 09 83 54 21-7b 22 77 69 6e 5f 76 65  d\....T!{"win_ve
00000255`5ff11620  72 22 3a 22 31 30 2e 30-2e 31 39 30 34 31 2e 33  r":"10.0.19041.3
00000255`5ff11630  31 35 35 22 2c 22 74 62-69 64 76 32 22 3a 22 41  155","tbidv2":"A
00000255`5ff11640  41 45 47 41 51 44 4b 6f-6b 7a 55 34 6b 55 47 6c  AEGAQDKokzU4kUGl
00000255`5ff11650  4f 66 2b 36 4e 45 6f 36-4a 48 57 4e 73 5a 66 47  Of+6NEo6JHWNsZfG
00000255`5ff11660  4d 53 37 2b 51 58 49 58-67 48 7a 62 41 54 4f 4a  MS7+QXIXgHzbATOJ
00000255`5ff11670  5c 2f 4e 57 45 4f 73 47-75 38 61 6b 4f 42 31 35  \/NWEOsGu8akOB15
00000255`5ff11680  62 46 42 77 76 6f 66 69-33 6d 6b 70 43 45 51 52  bFBwvofi3mkpCEQR
00000255`5ff11690  33 2b 44 68 68 6a 6b 67-63 4b 30 69 68 6d 57 5c  3+DhhjkgcK0ihmW\
00000255`5ff116a0  2f 61 4a 66 43 56 4f 51-58 49 75 54 41 31 33 4b  /aJfCVOQXIuTA13K
00000255`5ff116b0  36 47 44 4b 52 4a 7a 6a-43 34 62 72 7a 5a 5a 6b  6GDKRJzjC4brzZZk
00000255`5ff116c0  57 46 6b 4c 7a 51 6d 63-74 35 37 51 79 35 4d 4d  WFkLzQmct57Qy5MM
00000255`5ff116d0  30 78 52 35 7a 53 4f 6c-35 45 6c 79 31 52 4f 67  0xR5zSOl5Ely1ROg
00000255`5ff116e0  56 6a 58 46 67 6e 6f 31-48 62 6b 30 4a 34 41 4c  VjXFgno1Hbk0J4AL
00000255`5ff116f0  4f 52 75 6e 6d 6a 6a 5c-2f 70 70 6d 4a 66 69 70  ORunmjj\/ppmJfip
00000255`5ff11700  6d 58 69 52 6f 46 54 65-54 5c 2f 72 56 2b 56 50  mXiRoFTeT\/rV+VP
00000255`5ff11710  62 47 41 4c 57 47 44 5c-2f 44 2b 38 51 32 37 4c  bGALWGD\/D+8Q27L
00000255`5ff11720  6e 51 72 30 4b 72 4c 32-62 4d 46 35 76 7a 78 6b  nQr0KrL2bMF5vzxk
00000255`5ff11730  77 53 6c 58 4f 33 71 69-39 6e 44 55 73 33 70 34  wSlXO3qi9nDUs3p4
00000255`5ff11740  51 74 52 76 77 70 62 42-53 30 79 6a 57 71 70 57  QtRvwpbBS0yjWqpW
00000255`5ff11750  53 65 6b 52 48 68 51 50-4a 7a 70 4f 50 74 34 38  SekRHhQPJzpOPt48
00000255`5ff11760  6d 66 69 4f 53 51 63 4e-6e 54 46 74 2b 7a 33 4c  mfiOSQcNnTFt+z3L
00000255`5ff11770  63 30 71 6a 4a 45 63 38-74 70 55 52 63 63 74 6f  c0qjJEc8tpURccto
00000255`5ff11780  61 69 32 41 61 45 6e 38-66 36 56 67 30 6a 34 57  ai2AaEn8f6Vg0j4W
00000255`5ff11790  46 55 79 6b 4a 44 76 77-71 44 46 55 39 74 5c 2f  FUykJDvwqDFU9t\/
00000255`5ff117a0  46 41 77 45 41 41 51 3d-3d 22 2c 22 73 63 6f 70  FAwEAAQ==","scop
00000255`5ff117b0  65 22 3a 22 6f 70 65 6e-69 64 20 61 7a 61 22 2c  e":"openid aza",
00000255`5ff117c0  22 72 65 73 6f 75 72 63-65 22 3a 22 68 74 74 70  "resource":"http
00000255`5ff117d0  73 3a 5c 2f 5c 2f 6f 66-66 69 63 65 61 70 70 73  s:\/\/officeapps
00000255`5ff117e0  2e 6c 69 76 65 2e 63 6f-6d 22 2c 22 72 65 71 75  .live.com","requ
00000255`5ff117f0  65 73 74 5f 6e 6f 6e 63-65 22 3a 22 41 77 41 42  est_nonce":"AwAB
00000255`5ff11800  41 41 45 41 41 41 41 43-41 4f 7a 5f 42 51 44 30  AAEAAAACAOz_BQD0
00000255`5ff11810  5f 33 37 72 75 2d 4a 41-45 72 37 70 32 75 46 75  _37ru-JAEr7p2uFu
00000255`5ff11820  57 74 4a 72 44 50 47 6e-45 77 36 49 63 5a 45 6b  WtJrDPGnEw6IcZEk
00000255`5ff11830  52 62 56 5a 69 5a 4b 38-43 74 6c 6a 52 6a 46 4f  RbVZiZK8CtljRjFO
00000255`5ff11840  70 33 57 57 7a 74 2d 2d-64 43 7a 6f 42 75 71 62  p3WWzt--dCzoBuqb
00000255`5ff11850  32 69 77 50 48 69 62 4e-46 6e 55 2d 4f 46 37 32  2iwPHibNFnU-OF72
00000255`5ff11860  6d 45 50 47 64 5a 34 67-41 41 22 2c 22 72 65 66  mEPGdZ4gAA","ref
00000255`5ff11870  72 65 73 68 5f 74 6f 6b-65 6e 22 3a 22 30 2e 41  resh_token":"0.A
00000255`5ff11880  53 77 41 4a 5f 5a 53 55-38 48 6e 6b 45 43 70 6f  SwAJ_ZSU8HnkECpo
00000255`5ff11890  41 76 4c 78 50 48 4d 31-71 4a 68 68 79 62 7a 41  AvLxPHM1qJhhybzA
00000255`5ff118a0  39 39 41 69 6f 76 44 32-79 51 55 57 32 73 73 41  99AiovD2yQUW2ssA
00000255`5ff118b0  47 41 2e 41 67 41 42 41-41 41 41 41 41 44 2d 2d  GA.AgABAAAAAAD--
00000255`5ff118c0  44 4c 41 33 56 4f 37 51-72 64 64 67 4a 67 37 57  DLA3VO7QrddgJg7W
00000255`5ff118d0  65 76 72 41 67 44 73 5f-77 51 41 39 50 38 75 53  evrAgDs_wQA9P8uS
00000255`5ff118e0  5f 56 34 49 51 6a 74 4b-43 6b 70 53 4a 36 6e 50  _V4IQjtKCkpSJ6nP
00000255`5ff118f0  73 4b 57 32 62 32 53 34-57 33 55 45 61 4e 74 4e  sKW2b2S4W3UEaNtN
00000255`5ff11900  65 54 39 59 2d 61 6b 6b-6f 48 63 2d 41 36 42 5a  eT9Y-akkoHc-A6BZ
00000255`5ff11910  38 36 43 77 76 72 6c 5f-50 78 41 4f 61 50 41 4e  86Cwvrl_PxAOaPAN
00000255`5ff11920  75 46 2d 42 4d 79 4e 64-5f 51 46 76 4f 4e 4a 42  uF-BMyNd_QFvONJB
00000255`5ff11930  72 72 6d 4f 67 46 37 37-77 53 38 58 4c 69 73 6c  rrmOgF77wS8XLisl
00000255`5ff11940  53 45 55 77 48 73 48 65-70 42 54 4e 53 4a 54 30  SEUwHsHepBTNSJT0
00000255`5ff11950  48 4d 6f 66 71 4c 33 56-58 64 51 37 6e 62 55 75  HMofqL3VXdQ7nbUu
00000255`5ff11960  6b 53 69 78 30 32 74 76-5f 53 68 79 33 61 59 31  kSix02tv_Shy3aY1
00000255`5ff11970  5f 78 72 65 63 47 62 77-64 58 34 6c 57 52 32 4b  _xrecGbwdX4lWR2K
00000255`5ff11980  6d 63 79 79 4c 73 35 78-4d 6c 36 61 4c 76 69 4b  mcyyLs5xMl6aLviK
00000255`5ff11990  59 34 37 5a 64 5f 5f 46-43 48 61 77 6d 6f 4a 58  Y47Zd__FCHawmoJX
00000255`5ff119a0  31 45 7a 35 4d 50 6b 4b-33 6e 4b 53 38 6b 78 56  1Ez5MPkK3nKS8kxV
00000255`5ff119b0  52 6f 66 58 34 73 35 30-48 59 6a 69 46 74 41 51  RofX4s50HYjiFtAQ
00000255`5ff119c0  4a 61 72 78 68 70 45 5f-48 2d 46 48 64 57 71 38  JarxhpE_H-FHdWq8
00000255`5ff119d0  4b 59 36 37 76 33 6b 77-45 67 75 66 76 2d 73 74  KY67v3kwEgufv-st
00000255`5ff119e0  32 79 72 41 6d 36 4c 79-45 36 57 74 6e 30 4d 6b  2yrAm6LyE6Wtn0Mk
00000255`5ff119f0  42 6c 74 4c 71 6a 50 74-73 4e 76 65 37 6e 5f 49  BltLqjPtsNve7n_I
00000255`5ff11a00  47 47 50 4f 61 6c 58 71-6c 72 4d 50 4e 48 69 50  GGPOalXqlrMPNHiP
00000255`5ff11a10  47 47 75 52 64 79 6f 58-79 35 51 38 45 53 32 51  GGuRdyoXy5Q8ES2Q
00000255`5ff11a20  35 30 61 4e 62 39 67 42-54 44 70 4a 62 46 6c 4c  50aNb9gBTDpJbFlL
00000255`5ff11a30  44 61 35 6f 38 4a 55 72-4e 31 46 45 75 31 32 37  Da5o8JUrN1FEu127
00000255`5ff11a40  65 65 30 6b 52 46 5a 4d-75 55 53 50 50 74 62 58  ee0kRFZMuUSPPtbX
00000255`5ff11a50  64 74 30 56 50 78 4e 77-74 38 66 51 69 78 32 46  dt0VPxNwt8fQix2F
00000255`5ff11a60  31 6c 4b 78 36 65 76 66-6b 56 6d 46 53 6f 51 53  1lKx6evfkVmFSoQS
00000255`5ff11a70  43 53 76 4e 66 36 62 6d-73 78 5a 45 52 36 39 64  CSvNf6bmsxZER69d
00000255`5ff11a80  67 67 71 75 4e 79 68 71-6c 39 54 55 6f 66 4c 4a  ggquNyhql9TUofLJ
00000255`5ff11a90  48 33 78 41 35 47 56 37-4f 4f 56 45 7a 4f 56 33  H3xA5GV7OOVEzOV3
00000255`5ff11aa0  58 57 39 73 69 64 72 7a-6b 46 43 42 69 70 64 66  XW9sidrzkFCBipdf
00000255`5ff11ab0  4e 51 6c 67 5a 43 62 74-42 59 36 50 52 63 66 30  NQlgZCbtBY6PRcf0
00000255`5ff11ac0  4e 77 59 62 6f 31 75 32-7a 34 56 37 6d 68 73 48  NwYbo1u2z4V7mhsH
00000255`5ff11ad0  36 64 46 51 67 42 51 43-4a 39 64 32 41 46 44 48  6dFQgBQCJ9d2AFDH
00000255`5ff11ae0  41 32 33 72 49 5f 72 49-48 4d 5a 69 61 43 54 6c  A23rI_rIHMZiaCTl
00000255`5ff11af0  46 37 58 6c 4f 5a 41 4b-68 62 5a 73 35 70 37 75  F7XlOZAKhbZs5p7u
00000255`5ff11b00  59 71 64 4f 71 54 31 5f-34 37 5a 44 4e 4f 59 4e  YqdOqT1_47ZDNOYN
00000255`5ff11b10  51 68 54 6a 6b 30 62 61-4b 67 6d 39 56 71 62 74  QhTjk0baKgm9Vqbt
00000255`5ff11b20  59 42 67 51 38 4f 74 53-32 55 33 45 54 76 39 53  YBgQ8OtS2U3ETv9S
00000255`5ff11b30  75 50 4e 37 53 62 6c 69-34 58 71 52 32 43 39 43  uPN7Sbli4XqR2C9C
00000255`5ff11b40  32 4f 66 55 6c 4a 6c 55-56 5f 59 79 6d 72 6e 55  2OfUlJlUV_YymrnU
00000255`5ff11b50  43 56 55 30 59 45 54 61-6c 4c 50 4a 39 35 35 6d  CVU0YETalLPJ955m
00000255`5ff11b60  4e 6a 59 4e 73 4e 5f 79-74 75 67 4b 48 50 71 51  NjYNsN_ytugKHPqQ
00000255`5ff11b70  52 6b 73 49 61 35 73 53-43 48 4f 72 31 35 2d 53  RksIa5sSCHOr15-S
00000255`5ff11b80  35 70 78 47 50 6b 41 73-43 39 57 69 67 63 53 65  5pxGPkAsC9WigcSe
00000255`5ff11b90  68 61 4e 6e 6a 43 70 33-62 5f 30 74 6c 7a 5f 64  haNnjCp3b_0tlz_d
00000255`5ff11ba0  44 71 6b 32 49 37 75 5f-43 57 37 6c 66 63 53 2d  Dqk2I7u_CW7lfcS-
00000255`5ff11bb0  30 55 50 37 6b 4b 69 52-5f 70 64 70 7a 73 6d 41  0UP7kKiR_pdpzsmA
00000255`5ff11bc0  71 74 45 33 48 45 63 5a-6e 69 42 56 72 72 33 6e  qtE3HEcZniBVrr3n
00000255`5ff11bd0  44 45 4f 66 67 79 48 35-54 38 56 47 72 46 4c 55  DEOfgyH5T8VGrFLU
00000255`5ff11be0  73 53 6f 74 47 69 50 74-66 4f 6d 73 74 53 45 34  sSotGiPtfOmstSE4
00000255`5ff11bf0  49 52 5a 63 59 5a 75 37-72 4a 79 74 50 6c 36 66  IRZcYZu7rJytPl6f
00000255`5ff11c00  30 71 6c 52 75 51 6b 64-32 6f 74 46 50 66 79 6e  0qlRuQkd2otFPfyn
00000255`5ff11c10  47 53 48 38 70 4d 4f 6d-41 64 6c 30 45 51 5a 45  GSH8pMOmAdl0EQZE
00000255`5ff11c20  4f 35 78 65 2d 67 58 35-6b 39 47 5a 57 4a 75 55  O5xe-gX5k9GZWJuU
00000255`5ff11c30  7a 4a 77 63 58 6d 4e 68-55 34 32 65 49 50 69 45  zJwcXmNhU42eIPiE
00000255`5ff11c40  63 63 55 58 5a 71 43 63-69 2d 38 67 78 6b 78 7a  ccUXZqCci-8gxkxz
00000255`5ff11c50  4e 38 39 4f 37 44 6a 68-65 5a 43 65 4b 4c 2d 4c  N89O7DjheZCeKL-L
00000255`5ff11c60  72 39 76 64 54 42 50 77-79 64 6c 38 41 61 70 71  r9vdTBPwydl8Aapq
00000255`5ff11c70  49 31 4a 48 62 51 67 39-5f 38 67 2d 61 4b 59 36  I1JHbQg9_8g-aKY6
00000255`5ff11c80  6a 66 2d 2d 63 62 31 4f-69 50 66 37 6c 76 58 43  jf--cb1OiPf7lvXC
00000255`5ff11c90  77 70 33 47 75 37 78 35-7a 74 66 72 54 41 4e 76  wp3Gu7x5ztfrTANv
00000255`5ff11ca0  42 31 2d 5a 77 4e 6a 43-35 4d 56 4b 64 6b 38 68  B1-ZwNjC5MVKdk8h
00000255`5ff11cb0  73 64 66 6b 48 71 71 50-52 77 72 67 66 33 4f 50  sdfkHqqPRwrgf3OP
00000255`5ff11cc0  43 55 4e 7a 7a 7a 56 42-43 5f 6e 67 74 30 53 4b  CUNzzzVBC_ngt0SK
00000255`5ff11cd0  6e 56 55 32 7a 43 5a 7a-69 4d 71 6f 4d 36 4b 5f  nVU2zCZziMqoM6K_
00000255`5ff11ce0  42 32 63 4b 46 57 4d 52-6e 32 57 38 58 47 79 33  B2cKFWMRn2W8XGy3
00000255`5ff11cf0  36 6f 7a 43 74 6c 78 6f-41 42 37 31 37 6d 68 6a  6ozCtlxoAB717mhj
00000255`5ff11d00  4b 63 42 44 67 50 6e 45-63 35 79 43 6e 4c 34 79  KcBDgPnEc5yCnL4y
00000255`5ff11d10  56 52 6d 52 43 74 2d 66-74 33 75 4a 5a 69 44 22  VRmRCt-ft3uJZiD"
00000255`5ff11d20  2c 22 72 65 64 69 72 65-63 74 5f 75 72 69 22 3a  ,"redirect_uri":
00000255`5ff11d30  22 6d 73 2d 61 70 70 78-2d 77 65 62 3a 5c 2f 5c  "ms-appx-web:\/\
00000255`5ff11d40  2f 4d 69 63 72 6f 73 6f-66 74 2e 41 41 44 2e 42  /Microsoft.AAD.B
00000255`5ff11d50  72 6f 6b 65 72 50 6c 75-67 69 6e 5c 2f 64 33 35  rokerPlugin\/d35
00000255`5ff11d60  39 30 65 64 36 2d 35 32-62 33 2d 34 31 30 32 2d  90ed6-52b3-4102-
00000255`5ff11d70  61 65 66 66 2d 61 61 64-32 32 39 32 61 62 30 31  aeff-aad2292ab01
00000255`5ff11d80  63 22 2c 22 69 73 73 22-3a 22 61 61 64 3a 62 72  c","iss":"aad:br
00000255`5ff11d90  6f 6b 65 72 70 6c 75 67-69 6e 22 2c 22 67 72 61  okerplugin","gra
00000255`5ff11da0  6e 74 5f 74 79 70 65 22-3a 22 72 65 66 72 65 73  nt_type":"refres
00000255`5ff11db0  68 5f 74 6f 6b 65 6e 22-2c 22 63 6c 69 65 6e 74  h_token","client
00000255`5ff11dc0  5f 69 64 22 3a 22 64 33-35 39 30 65 64 36 2d 35  _id":"d3590ed6-5
00000255`5ff11dd0  32 62 33 2d 34 31 30 32-2d 61 65 66 66 2d 61 61  2b3-4102-aeff-aa
00000255`5ff11de0  64 32 32 39 32 61 62 30-31 63 22 2c 22 61 75 64  d2292ab01c","aud
00000255`5ff11df0  22 3a 22 6c 6f 67 69 6e-2e 6d 69 63 72 6f 73 6f  ":"login.microso
00000255`5ff11e00  66 74 6f 6e 6c 69 6e 65-2e 63 6f 6d 22 7d        ftonline.com"}
0:009> g
Breakpoint 1 hit
AAD_Core!StringUtility::Base64Decode:
00007ff8`b2f116c0 4c8bdc          mov     r11,rsp
0:009> dq @rcx
000000c8`88bfe1e0  00000255`622087a8 00000255`00000000
000000c8`88bfe1f0  00000255`5fe64158 00000255`5feafb68
000000c8`88bfe200  00000255`5ff181c0 00000255`5ff181d8
000000c8`88bfe210  00000255`5ff181d8 00007ff8`b328def0
000000c8`88bfe220  00000000`00000001 00000255`5ff1b4a0
000000c8`88bfe230  00000000`00000003 00000255`5ff10df0
000000c8`88bfe240  00000255`5ff115e6 00000255`5ff115e6
000000c8`88bfe250  00000255`5ff18720 00000255`5ff18740
0:009> du 00000255`622087a8
00000255`622087a8  "AQAAAAEAAAABAAAA0Iyd3wEV0RGMegDA"
00000255`622087e8  "T8KX6wEAAABe2vskul1ERI9+Rlm/yqjn"
00000255`62208828  "AAAAAAIAAAAAABBmAAAAAQAAIAAAAIry"
00000255`62208868  "l7Owan+xkQ2MjBjZ+Ux88VV9VuSJe+CZ"
00000255`622088a8  "NHk/tmpCAAAAAA6AAAAAAgAAIAAAAI9n"
00000255`622088e8  "fpz2pAZzPU8neEj2O/crobRLFzCWMhYZ"
00000255`62208928  "IiaXyLdDMAAAALDILsgHSYINOF26K2dR"
00000255`62208968  "q42+1oF90D7vHgcH29AvQMg9NkaAvyQc"
00000255`622089a8  "m+pRWtPlNEMghkAAAAA4dOJlGmwgQMuY"
00000255`622089e8  "W2wQuydPER+tr6ZPGFECudix+xErRjZe"
00000255`62208a28  "FdnN93DV37zb/9IbvGFlw53oBd6/rJed"
00000255`62208a68  "Dkvlpqnp"
0:009> g
Breakpoint 3 hit
AAD_Core!NgcHelper::SignWithSymmetricPopKey:
00007ff8`b30d7460 4055            push    rbp
0:009> db @rcx l @rdx
00000255`5ff1c040  65 79 4a 72 5a 47 5a 66-64 6d 56 79 49 6a 6f 79  eyJrZGZfdmVyIjoy
00000255`5ff1c050  4c 43 4a 6a 64 48 67 69-4f 69 4a 4a 4f 44 45 35  LCJjdHgiOiJJODE5
00000255`5ff1c060  62 58 70 6b 57 56 51 35-61 56 56 47 54 32 39 35  bXpkWVQ5aVVGT295
00000255`5ff1c070  4d 30 4a 47 61 47 67 79-55 6d 4d 31 5a 6b 6c 4b  M0JGaGgyUmM1ZklK
00000255`5ff1c080  5a 7a 46 52 61 43 49 73-49 6d 46 73 5a 79 49 36  ZzFRaCIsImFsZyI6
00000255`5ff1c090  49 6b 68 54 4d 6a 55 32-49 6e 30 2e 65 79 4a 33  IkhTMjU2In0.eyJ3
00000255`5ff1c0a0  61 57 35 66 64 6d 56 79-49 6a 6f 69 4d 54 41 75  aW5fdmVyIjoiMTAu
00000255`5ff1c0b0  4d 43 34 78 4f 54 41 30-4d 53 34 7a 4d 54 55 31  MC4xOTA0MS4zMTU1
00000255`5ff1c0c0  49 69 77 69 64 47 4a 70-5a 48 59 79 49 6a 6f 69  IiwidGJpZHYyIjoi
00000255`5ff1c0d0  51 55 46 46 52 30 46 52-52 45 74 76 61 33 70 56  QUFFR0FRREtva3pV
00000255`5ff1c0e0  4e 47 74 56 52 32 78 50-5a 69 73 32 54 6b 56 76  NGtVR2xPZis2TkVv
00000255`5ff1c0f0  4e 6b 70 49 56 30 35 7a-57 6d 5a 48 54 56 4d 33  NkpIV05zWmZHTVM3
00000255`5ff1c100  4b 31 46 59 53 56 68 6e-53 48 70 69 51 56 52 50  K1FYSVhnSHpiQVRP
00000255`5ff1c110  53 6c 77 76 54 6c 64 46-54 33 4e 48 64 54 68 68  SlwvTldFT3NHdThh
00000255`5ff1c120  61 30 39 43 4d 54 56 69-52 6b 4a 33 64 6d 39 6d  a09CMTViRkJ3dm9m
00000255`5ff1c130  61 54 4e 74 61 33 42 44-52 56 46 53 4d 79 74 45  aTNta3BDRVFSMytE
00000255`5ff1c140  61 47 68 71 61 32 64 6a-53 7a 42 70 61 47 31 58  aGhqa2djSzBpaG1X
00000255`5ff1c150  58 43 39 68 53 6d 5a 44-56 6b 39 52 57 45 6c 31  XC9hSmZDVk9RWEl1
00000255`5ff1c160  56 45 45 78 4d 30 73 32-52 30 52 4c 55 6b 70 36  VEExM0s2R0RLUkp6
00000255`5ff1c170  61 6b 4d 30 59 6e 4a 36-57 6c 70 72 56 30 5a 72  akM0YnJ6WlprV0Zr
00000255`5ff1c180  54 48 70 52 62 57 4e 30-4e 54 64 52 65 54 56 4e  THpRbWN0NTdReTVN
00000255`5ff1c190  54 54 42 34 55 6a 56 36-55 30 39 73 4e 55 56 73  TTB4UjV6U09sNUVs
00000255`5ff1c1a0  65 54 46 53 54 32 64 57-61 6c 68 47 5a 32 35 76  eTFST2dWalhGZ25v
00000255`5ff1c1b0  4d 55 68 69 61 7a 42 4b-4e 45 46 4d 54 31 4a 31  MUhiazBKNEFMT1J1
00000255`5ff1c1c0  62 6d 31 71 61 6c 77 76-63 48 42 74 53 6d 5a 70  bm1qalwvcHBtSmZp
00000255`5ff1c1d0  63 47 31 59 61 56 4a 76-52 6c 52 6c 56 46 77 76  cG1YaVJvRlRlVFwv
00000255`5ff1c1e0  63 6c 59 72 56 6c 42 69-52 30 46 4d 56 30 64 45  clYrVlBiR0FMV0dE
00000255`5ff1c1f0  58 43 39 45 4b 7a 68 52-4d 6a 64 4d 62 6c 46 79  XC9EKzhRMjdMblFy
00000255`5ff1c200  4d 45 74 79 54 44 4a 69-54 55 59 31 64 6e 70 34  MEtyTDJiTUY1dnp4
00000255`5ff1c210  61 33 64 54 62 46 68 50-4d 33 46 70 4f 57 35 45  a3dTbFhPM3FpOW5E
00000255`5ff1c220  56 58 4d 7a 63 44 52 52-64 46 4a 32 64 33 42 69  VXMzcDRRdFJ2d3Bi
00000255`5ff1c230  51 6c 4d 77 65 57 70 58-63 58 42 58 55 32 56 72  QlMweWpXcXBXU2Vr
00000255`5ff1c240  55 6b 68 6f 55 56 42 4b-65 6e 42 50 55 48 51 30  UkhoUVBKenBPUHQ0
00000255`5ff1c250  4f 47 31 6d 61 55 39 54-55 57 4e 4f 62 6c 52 47  OG1maU9TUWNOblRG
00000255`5ff1c260  64 43 74 36 4d 30 78 6a-4d 48 46 71 53 6b 56 6a  dCt6M0xjMHFqSkVj
00000255`5ff1c270  4f 48 52 77 56 56 4a 6a-59 33 52 76 59 57 6b 79  OHRwVVJjY3RvYWky
00000255`5ff1c280  51 57 46 46 62 6a 68 6d-4e 6c 5a 6e 4d 47 6f 30  QWFFbjhmNlZnMGo0
00000255`5ff1c290  56 30 5a 56 65 57 74 4b-52 48 5a 33 63 55 52 47  V0ZVeWtKRHZ3cURG
00000255`5ff1c2a0  56 54 6c 30 58 43 39 47-51 58 64 46 51 55 46 52  VTl0XC9GQXdFQUFR
00000255`5ff1c2b0  50 54 30 69 4c 43 4a 7a-59 32 39 77 5a 53 49 36  PT0iLCJzY29wZSI6
00000255`5ff1c2c0  49 6d 39 77 5a 57 35 70-5a 43 42 68 65 6d 45 69  Im9wZW5pZCBhemEi
00000255`5ff1c2d0  4c 43 4a 79 5a 58 4e 76-64 58 4a 6a 5a 53 49 36  LCJyZXNvdXJjZSI6
00000255`5ff1c2e0  49 6d 68 30 64 48 42 7a-4f 6c 77 76 58 43 39 76  Imh0dHBzOlwvXC9v
00000255`5ff1c2f0  5a 6d 5a 70 59 32 56 68-63 48 42 7a 4c 6d 78 70  ZmZpY2VhcHBzLmxp
00000255`5ff1c300  64 6d 55 75 59 32 39 74-49 69 77 69 63 6d 56 78  dmUuY29tIiwicmVx
00000255`5ff1c310  64 57 56 7a 64 46 39 75-62 32 35 6a 5a 53 49 36  dWVzdF9ub25jZSI6
00000255`5ff1c320  49 6b 46 33 51 55 4a 42-51 55 56 42 51 55 46 42  IkF3QUJBQUVBQUFB
00000255`5ff1c330  51 30 46 50 65 6c 39 43-55 55 51 77 58 7a 4d 33  Q0FPel9CUUQwXzM3
00000255`5ff1c340  63 6e 55 74 53 6b 46 46-63 6a 64 77 4d 6e 56 47  cnUtSkFFcjdwMnVG
00000255`5ff1c350  64 56 64 30 53 6e 4a 45-55 45 64 75 52 58 63 32  dVd0SnJEUEduRXc2
00000255`5ff1c360  53 57 4e 61 52 57 74 53-59 6c 5a 61 61 56 70 4c  SWNaRWtSYlZaaVpL
00000255`5ff1c370  4f 45 4e 30 62 47 70 53-61 6b 5a 50 63 44 4e 58  OEN0bGpSakZPcDNX
00000255`5ff1c380  56 33 70 30 4c 53 31 6b-51 33 70 76 51 6e 56 78  V3p0LS1kQ3pvQnVx
00000255`5ff1c390  59 6a 4a 70 64 31 42 49-61 57 4a 4f 52 6d 35 56  YjJpd1BIaWJORm5V
00000255`5ff1c3a0  4c 55 39 47 4e 7a 4a 74-52 56 42 48 5a 46 6f 30  LU9GNzJtRVBHZFo0
00000255`5ff1c3b0  5a 30 46 42 49 69 77 69-63 6d 56 6d 63 6d 56 7a  Z0FBIiwicmVmcmVz
00000255`5ff1c3c0  61 46 39 30 62 32 74 6c-62 69 49 36 49 6a 41 75  aF90b2tlbiI6IjAu
00000255`5ff1c3d0  51 56 4e 33 51 55 70 66-57 6c 4e 56 4f 45 68 75  QVN3QUpfWlNVOEhu
00000255`5ff1c3e0  61 30 56 44 63 47 39 42-64 6b 78 34 55 45 68 4e  a0VDcG9Bdkx4UEhN
00000255`5ff1c3f0  4d 58 46 4b 61 47 68 35-59 6e 70 42 4f 54 6c 42  MXFKaGh5YnpBOTlB
00000255`5ff1c400  61 57 39 32 52 44 4a 35-55 56 56 58 4d 6e 4e 7a  aW92RDJ5UVVXMnNz
00000255`5ff1c410  51 55 64 42 4c 6b 46 6e-51 55 4a 42 51 55 46 42  QUdBLkFnQUJBQUFB
00000255`5ff1c420  51 55 46 45 4c 53 31 45-54 45 45 7a 56 6b 38 33  QUFELS1ETEEzVk83
00000255`5ff1c430  55 58 4a 6b 5a 47 64 4b-5a 7a 64 58 5a 58 5a 79  UXJkZGdKZzdXZXZy
00000255`5ff1c440  51 57 64 45 63 31 39 33-55 55 45 35 55 44 68 31  QWdEc193UUE5UDh1
00000255`5ff1c450  55 31 39 57 4e 45 6c 52-61 6e 52 4c 51 32 74 77  U19WNElRanRLQ2tw
00000255`5ff1c460  55 30 6f 32 62 6c 42 7a-53 31 63 79 59 6a 4a 54  U0o2blBzS1cyYjJT
00000255`5ff1c470  4e 46 63 7a 56 55 56 68-54 6e 52 4f 5a 56 51 35  NFczVUVhTnROZVQ5
00000255`5ff1c480  57 53 31 68 61 32 74 76-53 47 4d 74 51 54 5a 43  WS1ha2tvSGMtQTZC
00000255`5ff1c490  57 6a 67 32 51 33 64 32-63 6d 78 66 55 48 68 42  Wjg2Q3d2cmxfUHhB
00000255`5ff1c4a0  54 32 46 51 51 55 35 31-52 69 31 43 54 58 6c 4f  T2FQQU51Ri1CTXlO
00000255`5ff1c4b0  5a 46 39 52 52 6e 5a 50-54 6b 70 43 63 6e 4a 74  ZF9RRnZPTkpCcnJt
00000255`5ff1c4c0  54 32 64 47 4e 7a 64 33-55 7a 68 59 54 47 6c 7a  T2dGNzd3UzhYTGlz
00000255`5ff1c4d0  62 46 4e 46 56 58 64 49-63 30 68 6c 63 45 4a 55  bFNFVXdIc0hlcEJU
00000255`5ff1c4e0  54 6c 4e 4b 56 44 42 49-54 57 39 6d 63 55 77 7a  TlNKVDBITW9mcUwz
00000255`5ff1c4f0  56 6c 68 6b 55 54 64 75-59 6c 56 31 61 31 4e 70  VlhkUTduYlV1a1Np
00000255`5ff1c500  65 44 41 79 64 48 5a 66-55 32 68 35 4d 32 46 5a  eDAydHZfU2h5M2FZ
00000255`5ff1c510  4d 56 39 34 63 6d 56 6a-52 32 4a 33 5a 46 67 30  MV94cmVjR2J3ZFg0
00000255`5ff1c520  62 46 64 53 4d 6b 74 74-59 33 6c 35 54 48 4d 31  bFdSMkttY3l5THM1
00000255`5ff1c530  65 45 31 73 4e 6d 46 4d-64 6d 6c 4c 57 54 51 33  eE1sNmFMdmlLWTQ3
00000255`5ff1c540  57 6d 52 66 58 30 5a 44-53 47 46 33 62 57 39 4b  WmRfX0ZDSGF3bW9K
00000255`5ff1c550  57 44 46 46 65 6a 56 4e-55 47 74 4c 4d 32 35 4c  WDFFejVNUGtLM25L
00000255`5ff1c560  55 7a 68 72 65 46 5a 53-62 32 5a 59 4e 48 4d 31  UzhreFZSb2ZYNHM1
00000255`5ff1c570  4d 45 68 5a 61 6d 6c 47-64 45 46 52 53 6d 46 79  MEhZamlGdEFRSmFy
00000255`5ff1c580  65 47 68 77 52 56 39 49-4c 55 5a 49 5a 46 64 78  eGhwRV9ILUZIZFdx
00000255`5ff1c590  4f 45 74 5a 4e 6a 64 32-4d 32 74 33 52 57 64 31  OEtZNjd2M2t3RWd1
00000255`5ff1c5a0  5a 6e 59 74 63 33 51 79-65 58 4a 42 62 54 5a 4d  ZnYtc3QyeXJBbTZM
00000255`5ff1c5b0  65 55 55 32 56 33 52 75-4d 45 31 72 51 6d 78 30  eUU2V3RuME1rQmx0
00000255`5ff1c5c0  54 48 46 71 55 48 52 7a-54 6e 5a 6c 4e 32 35 66  THFqUHRzTnZlN25f
00000255`5ff1c5d0  53 55 64 48 55 45 39 68-62 46 68 78 62 48 4a 4e  SUdHUE9hbFhxbHJN
00000255`5ff1c5e0  55 45 35 49 61 56 42 48-52 33 56 53 5a 48 6c 76  UE5IaVBHR3VSZHlv
00000255`5ff1c5f0  57 48 6b 31 55 54 68 46-55 7a 4a 52 4e 54 42 68  WHk1UThFUzJRNTBh
00000255`5ff1c600  54 6d 49 35 5a 30 4a 55-52 48 42 4b 59 6b 5a 73  TmI5Z0JURHBKYkZs
00000255`5ff1c610  54 45 52 68 4e 57 38 34-53 6c 56 79 54 6a 46 47  TERhNW84SlVyTjFG
00000255`5ff1c620  52 58 55 78 4d 6a 64 6c-5a 54 42 72 55 6b 5a 61  RXUxMjdlZTBrUkZa
00000255`5ff1c630  54 58 56 56 55 31 42 51-64 47 4a 59 5a 48 51 77  TXVVU1BQdGJYZHQw
00000255`5ff1c640  56 6c 42 34 54 6e 64 30-4f 47 5a 52 61 58 67 79  VlB4Tnd0OGZRaXgy
00000255`5ff1c650  52 6a 46 73 53 33 67 32-5a 58 5a 6d 61 31 5a 74  RjFsS3g2ZXZma1Zt
00000255`5ff1c660  52 6c 4e 76 55 56 4e 44-55 33 5a 4f 5a 6a 5a 69  RlNvUVNDU3ZOZjZi
00000255`5ff1c670  62 58 4e 34 57 6b 56 53-4e 6a 6c 6b 5a 32 64 78  bXN4WkVSNjlkZ2dx
00000255`5ff1c680  64 55 35 35 61 48 46 73-4f 56 52 56 62 32 5a 4d  dU55aHFsOVRVb2ZM
00000255`5ff1c690  53 6b 67 7a 65 45 45 31-52 31 59 33 54 30 39 57  SkgzeEE1R1Y3T09W
00000255`5ff1c6a0  52 58 70 50 56 6a 4e 59-56 7a 6c 7a 61 57 52 79  RXpPVjNYVzlzaWRy
00000255`5ff1c6b0  65 6d 74 47 51 30 4a 70-63 47 52 6d 54 6c 46 73  emtGQ0JpcGRmTlFs
00000255`5ff1c6c0  5a 31 70 44 59 6e 52 43-57 54 5a 51 55 6d 4e 6d  Z1pDYnRCWTZQUmNm
00000255`5ff1c6d0  4d 45 35 33 57 57 4a 76-4d 58 55 79 65 6a 52 57  ME53WWJvMXUyejRW
00000255`5ff1c6e0  4e 32 31 6f 63 30 67 32-5a 45 5a 52 5a 30 4a 52  N21oc0g2ZEZRZ0JR
00000255`5ff1c6f0  51 30 6f 35 5a 44 4a 42-52 6b 52 49 51 54 49 7a  Q0o5ZDJBRkRIQTIz
00000255`5ff1c700  63 6b 6c 66 63 6b 6c 49-54 56 70 70 59 55 4e 55  cklfcklITVppYUNU
00000255`5ff1c710  62 45 59 33 57 47 78 50-57 6b 46 4c 61 47 4a 61  bEY3WGxPWkFLaGJa
00000255`5ff1c720  63 7a 56 77 4e 33 56 5a-63 57 52 50 63 56 51 78  czVwN3VZcWRPcVQx
00000255`5ff1c730  58 7a 51 33 57 6b 52 4f-54 31 6c 4f 55 57 68 55  XzQ3WkROT1lOUWhU
00000255`5ff1c740  61 6d 73 77 59 6d 46 4c-5a 32 30 35 56 6e 46 69  amswYmFLZ205VnFi
00000255`5ff1c750  64 46 6c 43 5a 31 45 34-54 33 52 54 4d 6c 55 7a  dFlCZ1E4T3RTMlUz
00000255`5ff1c760  52 56 52 32 4f 56 4e 31-55 45 34 33 55 32 4a 73  RVR2OVN1UE43U2Js
00000255`5ff1c770  61 54 52 59 63 56 49 79-51 7a 6c 44 4d 6b 39 6d  aTRYcVIyQzlDMk9m
00000255`5ff1c780  56 57 78 4b 62 46 56 57-58 31 6c 35 62 58 4a 75  VWxKbFVWX1l5bXJu
00000255`5ff1c790  56 55 4e 57 56 54 42 5a-52 56 52 68 62 45 78 51  VUNWVTBZRVRhbExQ
00000255`5ff1c7a0  53 6a 6b 31 4e 57 31 4f-61 6c 6c 4f 63 30 35 66  Sjk1NW1OallOc05f
00000255`5ff1c7b0  65 58 52 31 5a 30 74 49-55 48 46 52 55 6d 74 7a  eXR1Z0tIUHFRUmtz
00000255`5ff1c7c0  53 57 45 31 63 31 4e 44-53 45 39 79 4d 54 55 74  SWE1c1NDSE9yMTUt
00000255`5ff1c7d0  55 7a 56 77 65 45 64 51-61 30 46 7a 51 7a 6c 58  UzVweEdQa0FzQzlX
00000255`5ff1c7e0  61 57 64 6a 55 32 56 6f-59 55 35 75 61 6b 4e 77  aWdjU2VoYU5uakNw
00000255`5ff1c7f0  4d 32 4a 66 4d 48 52 73-65 6c 39 6b 52 48 46 72  M2JfMHRsel9kRHFr
00000255`5ff1c800  4d 6b 6b 33 64 56 39 44-56 7a 64 73 5a 6d 4e 54  Mkk3dV9DVzdsZmNT
00000255`5ff1c810  4c 54 42 56 55 44 64 72-53 32 6c 53 58 33 42 6b  LTBVUDdrS2lSX3Bk
00000255`5ff1c820  63 48 70 7a 62 55 46 78-64 45 55 7a 53 45 56 6a  cHpzbUFxdEUzSEVj
00000255`5ff1c830  57 6d 35 70 51 6c 5a 79-63 6a 4e 75 52 45 56 50  Wm5pQlZycjNuREVP
00000255`5ff1c840  5a 6d 64 35 53 44 56 55-4f 46 5a 48 63 6b 5a 4d  Zmd5SDVUOFZHckZM
00000255`5ff1c850  56 58 4e 54 62 33 52 48-61 56 42 30 5a 6b 39 74  VXNTb3RHaVB0Zk9t
00000255`5ff1c860  63 33 52 54 52 54 52 4a-55 6c 70 6a 57 56 70 31  c3RTRTRJUlpjWVp1
00000255`5ff1c870  4e 33 4a 4b 65 58 52 51-62 44 5a 6d 4d 48 46 73  N3JKeXRQbDZmMHFs
00000255`5ff1c880  55 6e 56 52 61 32 51 79-62 33 52 47 55 47 5a 35  UnVRa2Qyb3RGUGZ5
00000255`5ff1c890  62 6b 64 54 53 44 68 77-54 55 39 74 51 57 52 73  bkdTSDhwTU9tQWRs
00000255`5ff1c8a0  4d 45 56 52 57 6b 56 50-4e 58 68 6c 4c 57 64 59  MEVRWkVPNXhlLWdY
00000255`5ff1c8b0  4e 57 73 35 52 31 70 58-53 6e 56 56 65 6b 70 33  NWs5R1pXSnVVekp3
00000255`5ff1c8c0  59 31 68 74 54 6d 68 56-4e 44 4a 6c 53 56 42 70  Y1htTmhVNDJlSVBp
00000255`5ff1c8d0  52 57 4e 6a 56 56 68 61-63 55 4e 6a 61 53 30 34  RWNjVVhacUNjaS04
00000255`5ff1c8e0  5a 33 68 72 65 48 70 4f-4f 44 6c 50 4e 30 52 71  Z3hreHpOODlPN0Rq
00000255`5ff1c8f0  61 47 56 61 51 32 56 4c-54 43 31 4d 63 6a 6c 32  aGVaQ2VLTC1Mcjl2
00000255`5ff1c900  5a 46 52 43 55 48 64 35-5a 47 77 34 51 57 46 77  ZFRCUHd5ZGw4QWFw
00000255`5ff1c910  63 55 6b 78 53 6b 68 69-55 57 63 35 58 7a 68 6e  cUkxSkhiUWc5Xzhn
00000255`5ff1c920  4c 57 46 4c 57 54 5a 71-5a 69 30 74 59 32 49 78  LWFLWTZqZi0tY2Ix
00000255`5ff1c930  54 32 6c 51 5a 6a 64 73-64 6c 68 44 64 33 41 7a  T2lQZjdsdlhDd3Az
00000255`5ff1c940  52 33 55 33 65 44 56 36-64 47 5a 79 56 45 46 4f  R3U3eDV6dGZyVEFO
00000255`5ff1c950  64 6b 49 78 4c 56 70 33-54 6d 70 44 4e 55 31 57  dkIxLVp3TmpDNU1W
00000255`5ff1c960  53 32 52 72 4f 47 68 7a-5a 47 5a 72 53 48 46 78  S2RrOGhzZGZrSHFx
00000255`5ff1c970  55 46 4a 33 63 6d 64 6d-4d 30 39 51 51 31 56 4f  UFJ3cmdmM09QQ1VO
00000255`5ff1c980  65 6e 70 36 56 6b 4a 44-58 32 35 6e 64 44 42 54  enp6VkJDX25ndDBT
00000255`5ff1c990  53 32 35 57 56 54 4a 36-51 31 70 36 61 55 31 78  S25WVTJ6Q1p6aU1x
00000255`5ff1c9a0  62 30 30 32 53 31 39 43-4d 6d 4e 4c 52 6c 64 4e  b002S19CMmNLRldN
00000255`5ff1c9b0  55 6d 34 79 56 7a 68 59-52 33 6b 7a 4e 6d 39 36  Um4yVzhYR3kzNm96
00000255`5ff1c9c0  51 33 52 73 65 47 39 42-51 6a 63 78 4e 32 31 6f  Q3RseG9BQjcxN21o
00000255`5ff1c9d0  61 6b 74 6a 51 6b 52 6e-55 47 35 46 59 7a 56 35  aktjQkRnUG5FYzV5
00000255`5ff1c9e0  51 32 35 4d 4e 48 6c 57-55 6d 31 53 51 33 51 74  Q25MNHlWUm1SQ3Qt
00000255`5ff1c9f0  5a 6e 51 7a 64 55 70 61-61 55 51 69 4c 43 4a 79  ZnQzdUpaaUQiLCJy
00000255`5ff1ca00  5a 57 52 70 63 6d 56 6a-64 46 39 31 63 6d 6b 69  ZWRpcmVjdF91cmki
00000255`5ff1ca10  4f 69 4a 74 63 79 31 68-63 48 42 34 4c 58 64 6c  OiJtcy1hcHB4LXdl
00000255`5ff1ca20  59 6a 70 63 4c 31 77 76-54 57 6c 6a 63 6d 39 7a  YjpcL1wvTWljcm9z
00000255`5ff1ca30  62 32 5a 30 4c 6b 46 42-52 43 35 43 63 6d 39 72  b2Z0LkFBRC5Ccm9r
00000255`5ff1ca40  5a 58 4a 51 62 48 56 6e-61 57 35 63 4c 32 51 7a  ZXJQbHVnaW5cL2Qz
00000255`5ff1ca50  4e 54 6b 77 5a 57 51 32-4c 54 55 79 59 6a 4d 74  NTkwZWQ2LTUyYjMt
00000255`5ff1ca60  4e 44 45 77 4d 69 31 68-5a 57 5a 6d 4c 57 46 68  NDEwMi1hZWZmLWFh
00000255`5ff1ca70  5a 44 49 79 4f 54 4a 68-59 6a 41 78 59 79 49 73  ZDIyOTJhYjAxYyIs
00000255`5ff1ca80  49 6d 6c 7a 63 79 49 36-49 6d 46 68 5a 44 70 69  ImlzcyI6ImFhZDpi
00000255`5ff1ca90  63 6d 39 72 5a 58 4a 77-62 48 56 6e 61 57 34 69  cm9rZXJwbHVnaW4i
00000255`5ff1caa0  4c 43 4a 6e 63 6d 46 75-64 46 39 30 65 58 42 6c  LCJncmFudF90eXBl
00000255`5ff1cab0  49 6a 6f 69 63 6d 56 6d-63 6d 56 7a 61 46 39 30  IjoicmVmcmVzaF90
00000255`5ff1cac0  62 32 74 6c 62 69 49 73-49 6d 4e 73 61 57 56 75  b2tlbiIsImNsaWVu
00000255`5ff1cad0  64 46 39 70 5a 43 49 36-49 6d 51 7a 4e 54 6b 77  dF9pZCI6ImQzNTkw
00000255`5ff1cae0  5a 57 51 32 4c 54 55 79-59 6a 4d 74 4e 44 45 77  ZWQ2LTUyYjMtNDEw
00000255`5ff1caf0  4d 69 31 68 5a 57 5a 6d-4c 57 46 68 5a 44 49 79  Mi1hZWZmLWFhZDIy
00000255`5ff1cb00  4f 54 4a 68 59 6a 41 78-59 79 49 73 49 6d 46 31  OTJhYjAxYyIsImF1
00000255`5ff1cb10  5a 43 49 36 49 6d 78 76-5a 32 6c 75 4c 6d 31 70  ZCI6ImxvZ2luLm1p
00000255`5ff1cb20  59 33 4a 76 63 32 39 6d-64 47 39 75 62 47 6c 75  Y3Jvc29mdG9ubGlu
00000255`5ff1cb30  5a 53 35 6a 62 32 30 69-66 51                    ZS5jb20ifQ
0:009> db @r8 l @r9
00000255`5ff0b780  01 00 00 00 01 00 00 00-01 00 00 00 d0 8c 9d df  ................
00000255`5ff0b790  01 15 d1 11 8c 7a 00 c0-4f c2 97 eb 01 00 00 00  .....z..O.......
00000255`5ff0b7a0  5e da fb 24 ba 5d 44 44-8f 7e 46 59 bf ca a8 e7  ^..$.]DD.~FY....
00000255`5ff0b7b0  00 00 00 00 02 00 00 00-00 00 10 66 00 00 00 01  ...........f....
00000255`5ff0b7c0  00 00 20 00 00 00 8a f2-97 b3 b0 6a 7f b1 91 0d  .. ........j....
00000255`5ff0b7d0  8c 8c 18 d9 f9 4c 7c f1-55 7d 56 e4 89 7b e0 99  .....L|.U}V..{..
00000255`5ff0b7e0  34 79 3f b6 6a 42 00 00-00 00 0e 80 00 00 00 02  4y?.jB..........
00000255`5ff0b7f0  00 00 20 00 00 00 8f 67-7e 9c f6 a4 06 73 3d 4f  .. ....g~....s=O
00000255`5ff0b800  27 78 48 f6 3b f7 2b a1-b4 4b 17 30 96 32 16 19  'xH.;.+..K.0.2..
00000255`5ff0b810  22 26 97 c8 b7 43 30 00-00 00 b0 c8 2e c8 07 49  "&...C0........I
00000255`5ff0b820  82 0d 38 5d ba 2b 67 51-ab 8d be d6 81 7d d0 3e  ..8].+gQ.....}.>
00000255`5ff0b830  ef 1e 07 07 db d0 2f 40-c8 3d 36 46 80 bf 24 1c  ....../@.=6F..$.
00000255`5ff0b840  9b ea 51 5a d3 e5 34 43-20 86 40 00 00 00 38 74  ..QZ..4C .@...8t
00000255`5ff0b850  e2 65 1a 6c 20 40 cb 98-5b 6c 10 bb 27 4f 11 1f  .e.l @..[l..'O..
00000255`5ff0b860  ad af a6 4f 18 51 02 b9-d8 b1 fb 11 2b 46 36 5e  ...O.Q......+F6^
00000255`5ff0b870  15 d9 cd f7 70 d5 df bc-db ff d2 1b bc 61 65 c3  ....p........ae.
00000255`5ff0b880  9d e8 05 de bf ac 97 9d-0e 4b e5 a6 a9 e9        .........K....
0:009> dq @rsp+28
000000c8`88bfdf70  00000255`5ff18720 00007ff8`00000020
000000c8`88bfdf80  000000c8`88bfe298 00000000`00000000
000000c8`88bfdf90  00000255`00000000 00000000`00000018
000000c8`88bfdfa0  00000255`00000000 00000255`62280fa8
000000c8`88bfdfb0  00000255`5feda7d8 00000255`62280eb8
000000c8`88bfdfc0  00000255`62280e88 00000255`5fc70290
000000c8`88bfdfd0  00000000`00000030 00000255`62280fd8
000000c8`88bfdfe0  000000c8`88bfea78 00000000`00000001
0:009> db 00000255`5ff18720  l 20
00000255`5ff18720  4a f6 9a 91 5b d8 f8 63-15 1a 85 4d 52 0f 73 f7  J...[..c...MR.s.
00000255`5ff18730  4e 22 ec 0d bb 3f 0c 44-9d af 35 b8 98 10 32 04  N"...?.D..5...2.
0:009> gu
ModLoad: 00007ff8`cd100000 00007ff8`cd173000   C:\WINDOWS\system32\cryptngc.dll
ModLoad: 00007ff8`f7010000 00007ff8`f7043000   C:\WINDOWS\system32\DEVOBJ.dll
ModLoad: 00007ff8`f75e0000 00007ff8`f762e000   C:\WINDOWS\System32\cfgmgr32.dll
AAD_Core!JwsHelper::CreateJWS+0xe15:
00007ff8`b3079415 eb59            jmp     AAD_Core!JwsHelper::CreateJWS+0xe70 (00007ff8`b3079470)

0:009> db 000000c8`88bfe298
000000c8`88bfe298  a0 87 f1 5f 55 02 00 00-c0 87 f1 5f 55 02 00 00  ..._U......_U...
000000c8`88bfe2a8  c0 87 f1 5f 55 02 00 00-40 66 f1 5f 55 02 00 00  ..._U...@f._U...
000000c8`88bfe2b8  84 66 f1 5f 55 02 00 00-84 66 f1 5f 55 02 00 00  .f._U....f._U...
000000c8`88bfe2c8  00 16 f1 5f 55 02 00 00-0e 1e f1 5f 55 02 00 00  ..._U......_U...
000000c8`88bfe2d8  0e 1e f1 5f 55 02 00 00-80 2b 18 b3 f8 7f 00 00  ..._U....+......
000000c8`88bfe2e8  a0 2b 18 b3 f8 7f 00 00-e8 e1 bf 88 c8 00 00 00  .+..............
000000c8`88bfe2f8  00 00 00 00 00 00 00 00-0b 03 b8 3f 05 fd 00 00  ...........?....
000000c8`88bfe308  58 ea bf 88 c8 00 00 00-a0 a8 16 b3 f8 7f 00 00  X...............
0:009> dq 000000c8`88bfe298
000000c8`88bfe298  00000255`5ff187a0 00000255`5ff187c0
000000c8`88bfe2a8  00000255`5ff187c0 00000255`5ff16640
000000c8`88bfe2b8  00000255`5ff16684 00000255`5ff16684
000000c8`88bfe2c8  00000255`5ff11600 00000255`5ff11e0e
000000c8`88bfe2d8  00000255`5ff11e0e 00007ff8`b3182b80
000000c8`88bfe2e8  00007ff8`b3182ba0 000000c8`88bfe1e8
000000c8`88bfe2f8  00000000`00000000 0000fd05`3fb8030b
000000c8`88bfe308  000000c8`88bfea58 00007ff8`b316a8a0
0:009> dc 00000255`5ff187a0
00000255`5ff187a0  8a9620d0 a2b534db e80eddec 013fbc47  . ...4......G.?.
00000255`5ff187b0  0d4192a9 9c2febec 471bb04b 4c5da4bc  ..A.../.K..G..]L
00000255`5ff187c0  00000000 00000000 00000000 00000000  ................
00000255`5ff187d0  00000000 00000000 00000000 00000000  ................
00000255`5ff187e0  00000000 00000000 00000000 00000000  ................
00000255`5ff187f0  00000000 00000000 00000000 00000000  ................
00000255`5ff18800  00000000 00000000 00000000 00000000  ................
00000255`5ff18810  00000000 00000000 00000000 00000000  ................
0:009> dc 00000255`5ff187c0
00000255`5ff187c0  00000000 00000000 00000000 00000000  ................
00000255`5ff187d0  00000000 00000000 00000000 00000000  ................
00000255`5ff187e0  00000000 00000000 00000000 00000000  ................
00000255`5ff187f0  00000000 00000000 00000000 00000000  ................
00000255`5ff18800  00000000 00000000 00000000 00000000  ................
00000255`5ff18810  00000000 00000000 00000000 00000000  ................
00000255`5ff18820  00000000 00000000 00000000 00000000  ................
00000255`5ff18830  00000000 00000000 00000000 00000000  ................


POST /common/oauth2/token HTTP/1.1
Host: login.microsoftonline.com
Cookie: fpc=AtLuqEC-PtVLkkIVRkfbtB__KGSSAQAAADo5U9wOAAAA; x-ms-gateway-slice=estsfd; stsservicecookie=estsfd
Accept: */*
Content-Type: application/x-www-form-urlencoded
Client-Request-Id: 5ed68d8f-a6a4-4e71-8aba-f82a4f3b018e
Return-Client-Request-Id: true
Tb-Aad-Device-Family: 3
Tb-Aad-Env-Id: 10.0.19041.3155
Accept-Language: en-US
Accept-Encoding: gzip, deflate
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36 Edge/18.19045
Content-Length: 3068
Cache-Control: no-cache
Connection: close

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer&request=eyJrZGZfdmVyIjoyLCJjdHgiOiJJODE5bXpkWVQ5aVVGT295M0JGaGgyUmM1ZklKZzFRaCIsImFsZyI6IkhTMjU2In0.eyJ3aW5fdmVyIjoiMTAuMC4xOTA0MS4zMTU1IiwidGJpZHYyIjoiQUFFR0FRREtva3pVNGtVR2xPZis2TkVvNkpIV05zWmZHTVM3K1FYSVhnSHpiQVRPSlwvTldFT3NHdThha09CMTViRkJ3dm9maTNta3BDRVFSMytEaGhqa2djSzBpaG1XXC9hSmZDVk9RWEl1VEExM0s2R0RLUkp6akM0YnJ6WlprV0ZrTHpRbWN0NTdReTVNTTB4UjV6U09sNUVseTFST2dWalhGZ25vMUhiazBKNEFMT1J1bm1qalwvcHBtSmZpcG1YaVJvRlRlVFwvclYrVlBiR0FMV0dEXC9EKzhRMjdMblFyMEtyTDJiTUY1dnp4a3dTbFhPM3FpOW5EVXMzcDRRdFJ2d3BiQlMweWpXcXBXU2VrUkhoUVBKenBPUHQ0OG1maU9TUWNOblRGdCt6M0xjMHFqSkVjOHRwVVJjY3RvYWkyQWFFbjhmNlZnMGo0V0ZVeWtKRHZ3cURGVTl0XC9GQXdFQUFRPT0iLCJzY29wZSI6Im9wZW5pZCBhemEiLCJyZXNvdXJjZSI6Imh0dHBzOlwvXC9vZmZpY2VhcHBzLmxpdmUuY29tIiwicmVxdWVzdF9ub25jZSI6IkF3QUJBQUVBQUFBQ0FPel9CUUQwXzM3cnUtSkFFcjdwMnVGdVd0SnJEUEduRXc2SWNaRWtSYlZaaVpLOEN0bGpSakZPcDNXV3p0LS1kQ3pvQnVxYjJpd1BIaWJORm5VLU9GNzJtRVBHZFo0Z0FBIiwicmVmcmVzaF90b2tlbiI6IjAuQVN3QUpfWlNVOEhua0VDcG9Bdkx4UEhNMXFKaGh5YnpBOTlBaW92RDJ5UVVXMnNzQUdBLkFnQUJBQUFBQUFELS1ETEEzVk83UXJkZGdKZzdXZXZyQWdEc193UUE5UDh1U19WNElRanRLQ2twU0o2blBzS1cyYjJTNFczVUVhTnROZVQ5WS1ha2tvSGMtQTZCWjg2Q3d2cmxfUHhBT2FQQU51Ri1CTXlOZF9RRnZPTkpCcnJtT2dGNzd3UzhYTGlzbFNFVXdIc0hlcEJUTlNKVDBITW9mcUwzVlhkUTduYlV1a1NpeDAydHZfU2h5M2FZMV94cmVjR2J3ZFg0bFdSMkttY3l5THM1eE1sNmFMdmlLWTQ3WmRfX0ZDSGF3bW9KWDFFejVNUGtLM25LUzhreFZSb2ZYNHM1MEhZamlGdEFRSmFyeGhwRV9ILUZIZFdxOEtZNjd2M2t3RWd1ZnYtc3QyeXJBbTZMeUU2V3RuME1rQmx0THFqUHRzTnZlN25fSUdHUE9hbFhxbHJNUE5IaVBHR3VSZHlvWHk1UThFUzJRNTBhTmI5Z0JURHBKYkZsTERhNW84SlVyTjFGRXUxMjdlZTBrUkZaTXVVU1BQdGJYZHQwVlB4Tnd0OGZRaXgyRjFsS3g2ZXZma1ZtRlNvUVNDU3ZOZjZibXN4WkVSNjlkZ2dxdU55aHFsOVRVb2ZMSkgzeEE1R1Y3T09WRXpPVjNYVzlzaWRyemtGQ0JpcGRmTlFsZ1pDYnRCWTZQUmNmME53WWJvMXUyejRWN21oc0g2ZEZRZ0JRQ0o5ZDJBRkRIQTIzcklfcklITVppYUNUbEY3WGxPWkFLaGJaczVwN3VZcWRPcVQxXzQ3WkROT1lOUWhUamswYmFLZ205VnFidFlCZ1E4T3RTMlUzRVR2OVN1UE43U2JsaTRYcVIyQzlDMk9mVWxKbFVWX1l5bXJuVUNWVTBZRVRhbExQSjk1NW1OallOc05feXR1Z0tIUHFRUmtzSWE1c1NDSE9yMTUtUzVweEdQa0FzQzlXaWdjU2VoYU5uakNwM2JfMHRsel9kRHFrMkk3dV9DVzdsZmNTLTBVUDdrS2lSX3BkcHpzbUFxdEUzSEVjWm5pQlZycjNuREVPZmd5SDVUOFZHckZMVXNTb3RHaVB0Zk9tc3RTRTRJUlpjWVp1N3JKeXRQbDZmMHFsUnVRa2Qyb3RGUGZ5bkdTSDhwTU9tQWRsMEVRWkVPNXhlLWdYNWs5R1pXSnVVekp3Y1htTmhVNDJlSVBpRWNjVVhacUNjaS04Z3hreHpOODlPN0RqaGVaQ2VLTC1Mcjl2ZFRCUHd5ZGw4QWFwcUkxSkhiUWc5XzhnLWFLWTZqZi0tY2IxT2lQZjdsdlhDd3AzR3U3eDV6dGZyVEFOdkIxLVp3TmpDNU1WS2RrOGhzZGZrSHFxUFJ3cmdmM09QQ1VOenp6VkJDX25ndDBTS25WVTJ6Q1p6aU1xb002S19CMmNLRldNUm4yVzhYR3kzNm96Q3RseG9BQjcxN21oaktjQkRnUG5FYzV5Q25MNHlWUm1SQ3QtZnQzdUpaaUQiLCJyZWRpcmVjdF91cmkiOiJtcy1hcHB4LXdlYjpcL1wvTWljcm9zb2Z0LkFBRC5Ccm9rZXJQbHVnaW5cL2QzNTkwZWQ2LTUyYjMtNDEwMi1hZWZmLWFhZDIyOTJhYjAxYyIsImlzcyI6ImFhZDpicm9rZXJwbHVnaW4iLCJncmFudF90eXBlIjoicmVmcmVzaF90b2tlbiIsImNsaWVudF9pZCI6ImQzNTkwZWQ2LTUyYjMtNDEwMi1hZWZmLWFhZDIyOTJhYjAxYyIsImF1ZCI6ImxvZ2luLm1pY3Jvc29mdG9ubGluZS5jb20ifQ.0CCWits0taLs3Q7oR7w_AamSQQ3s6y-cS7AbR7ykXUw&client_info=1&windows_api_version=2.0.1&claims=%7b%22access_token%22%3a%7b%22xms_cc%22%3a%7b%22values%22%3a%5b%22CP1%22%5d%7d%7d%7d&msafed=0


0CCWits0taLs3Q7oR7w_AamSQQ3s6y-cS7AbR7ykXU

>>> s=base64.b64decode('0CCWits0taLs3Q7oR7w_AamSQQ3s6y-cS7AbR7ykXU')
>>> s
b'\xd0 \x96\x8a\xdb4\xb5\xa2\xec\xdd\x0e\xe8G\xbc\x00jd\x90C{:\xc9\xc4\xbb\x01\xb4{\xcaE\xd4'
>>>

en fait le base64decode, si on enleve les 8 premiers bytes
user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ hexdump  -C mbdpapi
00000000  01 00 00 00 d0 8c 9d df  01 15 d1 11 8c 7a 00 c0  |.............z..|
00000010  4f c2 97 eb 01 00 00 00  5e da fb 24 ba 5d 44 44  |O.......^..$.]DD|
00000020  8f 7e 46 59 bf ca a8 e7  00 00 00 00 02 00 00 00  |.~FY............|
00000030  00 00 10 66 00 00 00 01  00 00 20 00 00 00 8a f2  |...f...... .....|
00000040  97 b3 b0 6a 7f b1 91 0d  8c 8c 18 d9 f9 4c 7c f1  |...j.........L|.|
00000050  55 7d 56 e4 89 7b e0 99  34 79 3f b6 6a 42 00 00  |U}V..{..4y?.jB..|
00000060  00 00 0e 80 00 00 00 02  00 00 20 00 00 00 8f 67  |.......... ....g|
00000070  7e 9c f6 a4 06 73 3d 4f  27 78 48 f6 3b f7 2b a1  |~....s=O'xH.;.+.|
00000080  b4 4b 17 30 96 32 16 19  22 26 97 c8 b7 43 30 00  |.K.0.2.."&...C0.|
00000090  00 00 b0 c8 2e c8 07 49  82 0d 38 5d ba 2b 67 51  |.......I..8].+gQ|
000000a0  ab 8d be d6 81 7d d0 3e  ef 1e 07 07 db d0 2f 40  |.....}.>....../@|
000000b0  c8 3d 36 46 80 bf 24 1c  9b ea 51 5a d3 e5 34 43  |.=6F..$...QZ..4C|
000000c0  20 86 40 00 00 00 38 74  e2 65 1a 6c 20 40 cb 98  | .@...8t.e.l @..|
000000d0  5b 6c 10 bb 27 4f 11 1f  ad af a6 4f 18 51 02 b9  |[l..'O.....O.Q..|
000000e0  d8 b1 fb 11 2b 46 36 5e  15 d9 cd f7 70 d5 df bc  |....+F6^....p...|
000000f0  db ff d2 1b bc 61 65 c3  9d e8 05 de bf ac 97 9d  |.....ae.........|
00000100  0e 4b e5 a6 a9 e9                                 |.K....|
00000106

user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ pypykatz dpapi describe blob mbdpapi
== DPAPI_BLOB ==
version: 1
credential_guid: b'\xd0\x8c\x9d\xdf\x01\x15\xd1\x11\x8cz\x00\xc0O\xc2\x97\xeb'
masterkey_version: 1
masterkey_guid: 24fbda5e-5dba-4444-8f7e-4659bfcaa8e7
flags: FLAGS.0
description_length: 2
description: b'\x00\x00'
crypto_algorithm: ALGORITHMS.CALG_AES_256
crypto_algorithm_length: 256
salt_length: 32
salt: b'\x8a\xf2\x97\xb3\xb0j\x7f\xb1\x91\r\x8c\x8c\x18\xd9\xf9L|\xf1U}V\xe4\x89{\xe0\x994y?\xb6jB'
HMAC_key_length: 0
HMAC_key: b''
hash_algorithm: ALGORITHMS.CALG_SHA_512
HMAC: b'\x8fg~\x9c\xf6\xa4\x06s=O\'xH\xf6;\xf7+\xa1\xb4K\x170\x962\x16\x19"&\x97\xc8\xb7C'
data_length: 48
data: b'\xb0\xc8.\xc8\x07I\x82\r8]\xba+gQ\xab\x8d\xbe\xd6\x81}\xd0>\xef\x1e\x07\x07\xdb\xd0/@\xc8=6F\x80\xbf$\x1c\x9b\xeaQZ\xd3\xe54C \x86'
signature_length: 64
signature: b"8t\xe2e\x1al @\xcb\x98[l\x10\xbb'O\x11\x1f\xad\xaf\xa6O\x18Q\x02\xb9\xd8\xb1\xfb\x11+F6^\x15\xd9\xcd\xf7p\xd5\xdf\xbc\xdb\xff\xd2\x1b\xbcae\xc3\x9d\xe8\x05\xde\xbf\xac\x97\x9d\x0eK\xe5\xa6\xa9\xe9"
hash_algorithm_length: 512
HMAC_length: 32
to_sign: b'\x01\x00\x00\x00^\xda\xfb$\xba]DD\x8f~FY\xbf\xca\xa8\xe7\x00\x00\x00\x00\x02\x00\x00\x00\x00\x00\x10f\x00\x00\x00\x01\x00\x00 \x00\x00\x00\x8a\xf2\x97\xb3\xb0j\x7f\xb1\x91\r\x8c\x8c\x18\xd9\xf9L|\xf1U}V\xe4\x89{\xe0\x994y?\xb6jB\x00\x00\x00\x00\x0e\x80\x00\x00\x00\x02\x00\x00 \x00\x00\x00\x8fg~\x9c\xf6\xa4\x06s=O\'xH\xf6;\xf7+\xa1\xb4K\x170\x962\x16\x19"&\x97\xc8\xb7C0\x00\x00\x00\xb0\xc8.\xc8\x07I\x82\r8]\xba+gQ\xab\x8d\xbe\xd6\x81}\xd0>\xef\x1e\x07\x07\xdb\xd0/@\xc8=6F\x80\xbf$\x1c\x9b\xeaQZ\xd3\xe54C \x86'

user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ find /mnt/c/Windows/System32/Microsoft/Protect/ -iname 24fbda5e*
/mnt/c/Windows/System32/Microsoft/Protect/S-1-5-18/User/24fbda5e-5dba-4444-8f7e-4659bfcaa8e7
user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$



pypykatz dpapi masterkey /mnt/c/Users/admin/AppData/Roaming/Microsoft/Protect/S-1-5-21-1165702034-2798065105-460694140-1000/24fbda5e-5dba-4444-8f7e-4659bfcaa8e7 admin_prekey.json  -o 24fbda5e-5dba-4444-8f7e-4659bfcaa8e7_mkey.json

user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ pypykatz dpapi masterkey /mnt/c/Windows/System32/Microsoft/Protect/S-1-5-18/User/24fbda5e-5dba-4444-8f7e-4659bfcaa8e7  userkey.json   -o 24fbda5e-5dba-4444-8f7e-4659bfcaa8e7_mkey.json
user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$

user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ cat mbdpapi |  hexdump -ve '1/1 "%02x"'
01000000d08c9ddf0115d1118c7a00c04fc297eb010000005edafb24ba5d44448f7e4659bfcaa8e7000000000200000000001066000000010000200000008af297b3b06a7fb1910d8c8c18d9f94c7cf1557d56e4897be09934793fb66a42000000000e80000000020000200000008f677e9cf6a406733d4f277848f63bf72ba1b44b173096321619222697c8b74330000000b0c82ec80749820d385dba2b6751ab8dbed6817dd03eef1e0707dbd02f40c83d364680bf241c9bea515ad3e534432086400000003874e2651a6c2040cb985b6c10bb274f111fadafa64f185102b9d8b1fb112b46365e15d9cdf770d5dfbcdbffd21bbc6165c39de805debfac979d0e4be5a6a9e9


user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ pypykatz dpapi blob 24fbda5e-5dba-4444-8f7e-4659bfcaa8e7_mkey.json  01000000d08c9ddf0115d1118c7a00c04fc297eb010000005edafb24ba5d44448f7e4659bfcaa8e7000000000200000000001066000000010000200000008af297b3b06a7fb1910d8c8c18d9f94c7cf1557d56e4897be09934793fb66a42000000000e80000000020000200000008f677e9cf6a406733d4f277848f63bf72ba1b44b173096321619222697c8b74330000000b0c82ec80749820d385dba2b6751ab8dbed6817dd03eef1e0707dbd02f40c83d364680bf241c9bea515ad3e534432086400000003874e2651a6c2040cb985b6c10bb274f111fadafa64f185102b9d8b1fb112b46365e15d9cdf770d5dfbcdbffd21bbc6165c39de805debfac979d0e4be5a6a9e9
HEX: 4d7d4c06f6ef104f5785aecc17e97763e0d6234b5042aee18d0d54052fce81ca
```


# Stored AAD.Broker plugin token

Base64 encoded. Header `3-1` or `3-0`
```
C:\Users\admin\AppData\Local\Packages\Microsoft.AAD.BrokerPlugin_cw5n1h2txyewy\LocalState\u_55vbf0cmtf27gg0e2m3irpl3\p_g7m2ag339emk5tr0k5uuafh1
3-1MIIHmAYJKoZIhvcNAQcDoIIHiTCCB4UCAQIxggF6ooIBdgIBBDCCATgEggEGAQAAANCMnd8BFdERjHoAwE/Cl+sBAAAAd0bP420X7k6tA60jyjJqMgAAAAACAAAAAAAQZgAAAAEAACAAAACky0QY0IsO40BcBlOWdTHYJ/IQWJrv2X4VkosTgO/9dwAAAAAOgAAAAAIAACAAAAB70NTPo3nlcs8/9zicwPYm4n+2FrVUN4OsQXbN7xvr7zAAAADhVFbCik1+d7qnspaA4qTTPX5df+gc0bDmadIVYJWVn2SfMIB2XqsLPRvP2lVIiOdAAAAA8Bf2zPs9JQqWcr6XX4mzrHO3D6+OVLYQ0TLpwvKVMB1r8+/0qoxQz3vTmQsusDcax70oOVlPlyYodTd7hCkb3jAsBgkrBgEEAYI3SgEwHwYKKwYBBAGCN0oBCDARMA8wDQwFTE9DQUwMBHVzZXIwCwYJYIZIAWUDBAEtBCg3Oxe7Jx0o/sODrDR5W90f6AaXZT9cRZWt83CZ284aZFeVpt9nFDz5MIIGAAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAzyjYzFG4Hi+OHK5CUCARCAggXRF7795Ui9C/B10Oi+IADXN04Ke1iFS9xaCb840JJYmf0x5Lojj8ZptPuZpktCm9d3vahQDgyQvsBaALjChR4Qi0rWRE8Oocq+j0VqiQmHYTKZ6YxGLLtLjCQcdUrZL62uIK/10jNc5JUKeISl7EFSH7FQu7FAbY4huBTbebzu8LqRcS2E70U4RN/COiG4YyqY5G8x9eIy89Wt85Ayh6lcy+WZZY2HI8wG70dIqYBDY8jJ9UsB2IGpBXAZttcWpA8idIDQkt5NV8/9/f4FQM1E7tCW5OaGvYVbnbuFwrXq5Lgvjlc2Hjdi8SGPsYRpcqW9S58x6reUkxna1tgjRI+XaFeo3h88crcuPnpcxosPMLHDUL7o+ekxNElgKQ0oR7GOcM11fN2rdTy9mUKdtml7i2ad/6mqRcVPEZNDD787b2q3TMzOJAS47F7Mjptkffl0I58IHZKJzUKhvCCySasETfTUpvNict7XOcQiCnJyv5G08QEBBDEznpVT3eWExuSm+QcQZg+3CrE6aNkuDJP4qlH3fp6BWArFlf/omViObULd69iJTq1BVFmE6E+ZjgeXj364E6CH5McfjJAYkXtjgknYOYXeOXE8DOJmIuJ7628aTFp2B3MWN7ZnbsKtzyavPl1Eq6u6dincgKIawgcb/tnec8fFmceWBexU+m8A/FourzSLodr3DuU8zgRqqJ2M8whqO01pP4IoUUUXnADYtm8iQGSEqwnxjOz2LkefQU1Eiw8z0akIEyMYmxdZqRLRl6+THexOdxu/7v1CzOLysU9j6gNomR8S2l8jxpb05IqKz9RZIst7XCNvS2KCC9jSw+XWCKja9rXOljx4eQ1+iKrp4ZKzIHz8rPQlE+/pSYntsgUQjJnBnLT3Mcc6lb8+vgx81z1Vf6iFuy3JpbJVFQSRzKhfI4AL0Ng2vftBWvgUkkm/Wtr0/gNC+2re9aYMSKRNJd9ySsuJfZNF5SpkdKdxXtCrbYCBZ6fawC0e0AH/XcvfiRA0esoHZGYe5X1SIJf3FwSGx+n2sv0dMgf0THibxS4IdUswzU/tEbzday9DJwi/HtgqGUTl5vBvShdxPMgGKft9o1IvnphJvEYjr9hkzufX5iFm1+Vf7bwvyv6/FTaaYloiT8ycOzkhQHRqnl9A33aoboBB1PFISGpPWvwI7maOIv4G4P4qMeOK+jTWAYTSJ0vBjPszio5vDPE1JGqwrY0xY6MlkIFBKMe5jz5X7+Nk5U83YxKK/6o6Ve/UOyM5cSmRIpcLWyrSLDUinMHaOcRNMtWRPVvPlkb+AE8w7Z2FenpLK4B7fwvB+N0HVUDNEs7Wg3Zn2KpZoRpxDyLzDYfnTEvlmASSNpMiRrOYjQ9yhnd6t3oD5WaeIiZz9sl9jUuFXiRwxcpcJM5QJdYymbth/ue2uh8S0FC15z+2BpiwtDbF9V67UoYk7JwcXBIlX144cL2JxrcTIOeE5Tmgt8fvYGJkUZFlL9PEORb0MniafzQoClcoWFNnpTLbWvC8ACkLIQsa0HiOFiz0XMxJv1+lRPzLz658AuFKi9wZNCl3FimnTiXce9G/+KLskSQtroYcqWmDMsX/23hj5wiDx3ZTQn2vE168QH+7HQcDk2ZgCzJxOgLbka3HonjNiyPvGEz5HLG3ZnO32eFE7ntPeRYrZMApBBlDH9khZhGzH06FtGtrzTAh8cqnegi7VfBcxyQ3Ge815TEVCfn64FLGgjMc4U7EbxXsRvUUy5ACFbYV153LxoNAM6BXrthMwlpFtyi/fgFPYLEw4Bseierr7zw/JsF1R9ftm3X56tbtSw0oizg/YvodRCUbLWKJTcxikbQenDi1kGyiBO51msGHE9tzDXdMRsOHvx1QWT0h+7D0H8vVw/B2bGicq52YHn70ts36XRdemgKRB4IIs/DZP0Dv9gJPv0SlUbxsbnY5MWWmCv8KjcVjmOlnTnxwytHstfz8Zdskvs3TaNeO8A==
```

```
void __fastcall Packer::V3::Unpack(const wchar_t *Str1, int *a2, struct SecureBuffer *a3)
{
  struct SecureBuffer *v3; // rdi
  int *v4; // r14
  const wchar_t *v5; // rsi
  wchar_t v6; // bx
  const struct _GUID *v7; // r8
  const struct DebugContext *v8; // rax
  __int64 v9; // r8
  __int64 v10; // r9
  const struct DebugContext *v11; // rax
  __int64 v12; // r8
  __int64 v13; // r9
  char v14; // [rsp+38h] [rbp-90h]
  char v15; // [rsp+60h] [rbp-68h]
  __int128 v16; // [rsp+88h] [rbp-40h]
  __int64 v17; // [rsp+98h] [rbp-30h]

  v3 = a3;
  v4 = a2;
  v5 = Str1;
  if ( wcsncmp(Str1, L"3-1", 3ui64) && wcsncmp(v5, L"3-0", 3ui64) )
  {
    v11 = (const struct DebugContext *)DebugContext::DebugContext(
                                         (DebugContext *)&v16,
                                         L"onecoreuap\\ds\\ext\\aad\\lib\\sharedrt\\Packer.cpp",
                                         33,
                                         L"Packer::V3::Unpack");
    Exception::Exception((Exception *)&v14, v11, 0xCAA40001);
    CxxThrowException_0(&v14, &TI1_AVException__, v12, v13);
  }
  v6 = v5[2];
  _mm_storeu_si128((__m128i *)&v16, (__m128i)0i64);
  v17 = 0i64;
  Packer::Base64Decode(v5 + 3, v3);
  if ( v6 == '0' )
    Packer::HashUnprotect(v3, (struct SecureBuffer *)&v16);
  else
    ProtectData::Unprotect(
      *(const unsigned __int8 **)v3,
      *((_DWORD *)v3 + 2) - *(unsigned __int64 *)v3,
      v7,
      (struct SecureBuffer *)&v16);
  Packer::Uncompress((const struct SecureBuffer *)&v16, v3);
  if ( *((_QWORD *)v3 + 1) - *(_QWORD *)v3 < 4ui64 )
  {
    v8 = (const struct DebugContext *)DebugContext::DebugContext(
                                        (DebugContext *)&v14,
                                        L"onecoreuap\\ds\\ext\\aad\\lib\\sharedrt\\Packer.cpp",
                                        64,
                                        L"Packer::V3::Unpack");
    Exception::Exception((Exception *)&v15, v8, 0xCAA40001);
    CxxThrowException_0(&v15, &TI1_AVException__, v9, v10);
  }
  *v4 = **(_DWORD **)v3;
  if ( (_QWORD)v16 )
    operator delete((void *)v16);
}
```

```
// positive sp value has been detected, the output may be wrong!
void __fastcall Packer::HashUnprotect(const struct SecureBuffer *a1, struct SecureBuffer *a2)
{
  struct SecureBuffer *v2; // r15
  const struct SecureBuffer *v3; // r14
  __int64 v4; // rbx
  __int64 v5; // rdi
  int v6; // eax
  size_t v7; // rbx
  void *v8; // r13
  __int64 v9; // rbx
  __int64 v10; // rsi
  __int64 v11; // r12
  __int64 v12; // r14
  __int64 v13; // rdx
  const struct DebugContext *v14; // rax
  __int64 v15; // r8
  __int64 v16; // r9
  const struct DebugContext *v17; // rax
  __int64 v18; // r8
  __int64 v19; // r9
  size_t v20; // [rsp+8h] [rbp-F8h]
  __int64 v21; // [rsp+10h] [rbp-F0h]
  __int64 v22; // [rsp+38h] [rbp-C8h]
  char v23; // [rsp+88h] [rbp-78h]
  char v24; // [rsp+A0h] [rbp-60h]
  __int64 v25; // [rsp+130h] [rbp+30h]
  unsigned int v26; // [rsp+138h] [rbp+38h]
  __int128 v27; // [rsp+140h] [rbp+40h]
  __int64 v28; // [rsp+150h] [rbp+50h]

  v2 = a2;
  v3 = a1;
  v4 = Windows::Security::Cryptography::Core::HashAlgorithmNames::Sha1::get();
  v5 = Windows::Security::Cryptography::Core::HashAlgorithmProvider::OpenAlgorithm(v4);
  WindowsDeleteString_0(v4);
  _mm_storeu_si128((__m128i *)&v27, (__m128i)0i64);
  v28 = 0i64;
  v6 = (*(__int64 (__fastcall **)(__int64))(*(_QWORD *)v5 + 56i64))(v5);
  if ( v6 < 0 )
  {
    __abi_WinRTraiseException(v6);
    __debugbreak();
    goto LABEL_16;
  }
  v7 = (signed int)v26;
  if ( *((_QWORD *)v3 + 1) - *(_QWORD *)v3 <= (unsigned __int64)v26 )
  {
LABEL_16:
    v17 = (const struct DebugContext *)DebugContext::DebugContext(
                                         (DebugContext *)&v23,
                                         L"onecoreuap\\ds\\ext\\aad\\lib\\sharedrt\\Packer.WinRT.cpp",
                                         46,
                                         L"Packer::HashUnprotect");
    Exception::Exception((Exception *)&v22, v17, 0xCAA40001);
    CxxThrowException_0(&v22, &TI1_AVException__, v18, v19);
  }
  std::vector<unsigned char,std::allocator<unsigned char>>::_Insert<unsigned char const *>(
    &v27,
    0i64,
    &Packer::s_EntropyGUID,
    L"TB cache");
  v20 = v7;
  std::vector<unsigned char,std::allocator<unsigned char>>::_Insert<unsigned char const *>(
    &v27,
    *((_QWORD *)&v27 + 1),
    *(_QWORD *)v3,
    *((_QWORD *)v3 + 1) - v7);
  v8 = (void *)v27;
  Platform::ArrayReference<unsigned char,1>::Init(&v24, v27, *((_QWORD *)&v27 + 1) - v27);
  v9 = Windows::Security::Cryptography::CryptographicBuffer::CreateFromByteArray(&v24);
  v25 = 0i64;
  v10 = Windows::Storage::IStorageFile::OpenAsync(v5, v9);
  v25 = 0i64;
  Windows::Security::Cryptography::CryptographicBuffer::CopyToByteArray(v10, &v25);
  v11 = *((_QWORD *)v3 + 1);
  v21 = *(_QWORD *)v3;
  v12 = v25;
  if ( memcmp_0(*(const void **)(v25 + 80), (const void *)(v11 - v20), v20) )
  {
    v14 = (const struct DebugContext *)DebugContext::DebugContext(
                                         (DebugContext *)&v23,
                                         L"onecoreuap\\ds\\ext\\aad\\lib\\sharedrt\\Packer.WinRT.cpp",
                                         59,
                                         L"Packer::HashUnprotect");
    Exception::Exception((Exception *)&v22, v14, 0xCAA40001);
    CxxThrowException_0(&v22, &TI1_AVException__, v15, v16);
  }
  v13 = *(_QWORD *)v2;
  *((_QWORD *)v2 + 1) = *(_QWORD *)v2;
  std::vector<unsigned char,std::allocator<unsigned char>>::_Insert<unsigned char const *>(v2, v13, v21, v11 - v20);
  if ( v12 )
    (*(void (__fastcall **)(__int64))(*(_QWORD *)v12 + 16i64))(v12);
  if ( v10 )
    (*(void (__fastcall **)(__int64))(*(_QWORD *)v10 + 16i64))(v10);
  if ( v9 )
    (*(void (__fastcall **)(__int64))(*(_QWORD *)v9 + 16i64))(v9);
  if ( v8 )
    operator delete(v8);
  (*(void (__fastcall **)(__int64))(*(_QWORD *)v5 + 16i64))(v5);
}
```


Wrote a custom UWP app to decode it. Removed the first byte and got this error.
```
System.Exception: ASN1 bad tag value met. (Exception from HRESULT: 0x8009310B)
   at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() + 0x21
```


Actually ASN1 shit..
https://lapo.it/asn1js/

```
$ openssl asn1parse  -in t -inform der -i
    0:d=0  hl=4 l=1944 cons: SEQUENCE
    4:d=1  hl=2 l=   9 prim:  OBJECT            :pkcs7-envelopedData
   15:d=1  hl=4 l=1929 cons:  cont [ 0 ]
   19:d=2  hl=4 l=1925 cons:   SEQUENCE
   23:d=3  hl=2 l=   1 prim:    INTEGER           :02
   26:d=3  hl=4 l= 378 cons:    SET
   30:d=4  hl=4 l= 374 cons:     cont [ 2 ]
   34:d=5  hl=2 l=   1 prim:      INTEGER           :04
   37:d=5  hl=4 l= 312 cons:      SEQUENCE
   41:d=6  hl=4 l= 262 prim:       OCTET STRING      [HEX DUMP]:01000000D08C9DDF0115D1118C7A00C04FC297EB010000007746CFE36D17EE4EAD03AD23CA326A3200000000020000000000106600000001000020000000A4CB4418D08B0EE3405C0653967531D827F210589AEFD97E15928B1380EFFD77000000000E80000000020000200000007BD0D4CFA379E572CF3FF7389CC0F626E27FB616B5543783AC4176CDEF1BEBEF30000000E15456C28A4D7E77BAA7B29680E2A4D33D7E5D7FE81CD1B0E669D2156095959F649F3080765EAB0B3D1BCFDA554888E740000000F017F6CCFB3D250A9672BE975F89B3AC73B70FAF8E54B610D132E9C2F295301D6BF3EFF4AA8C50CF7BD3990B2EB0371AC7BD2839594F97262875377B84291BDE
  307:d=6  hl=2 l=  44 cons:       SEQUENCE
  309:d=7  hl=2 l=   9 prim:        OBJECT            :1.3.6.1.4.1.311.74.1
  320:d=7  hl=2 l=  31 cons:        SEQUENCE
  322:d=8  hl=2 l=  10 prim:         OBJECT            :1.3.6.1.4.1.311.74.1.8
  334:d=8  hl=2 l=  17 cons:         SEQUENCE
  336:d=9  hl=2 l=  15 cons:          SEQUENCE
  338:d=10 hl=2 l=  13 cons:           SEQUENCE
  340:d=11 hl=2 l=   5 prim:            UTF8STRING        :LOCAL
  347:d=11 hl=2 l=   4 prim:            UTF8STRING        :user
  353:d=5  hl=2 l=  11 cons:      SEQUENCE
  355:d=6  hl=2 l=   9 prim:       OBJECT            :id-aes256-wrap
  366:d=5  hl=2 l=  40 prim:      OCTET STRING      [HEX DUMP]:373B17BB271D28FEC383AC34795BDD1FE80697653F5C4595ADF37099DBCE1A645795A6DF67143CF9
  408:d=3  hl=4 l=1536 cons:    SEQUENCE
  412:d=4  hl=2 l=   9 prim:     OBJECT            :pkcs7-data
  423:d=4  hl=2 l=  30 cons:     SEQUENCE
  425:d=5  hl=2 l=   9 prim:      OBJECT            :aes-256-gcm
  436:d=5  hl=2 l=  17 cons:      SEQUENCE
  438:d=6  hl=2 l=  12 prim:       OCTET STRING      [HEX DUMP]:F28D8CC51B81E2F8E1CAE425
  452:d=6  hl=2 l=   1 prim:       INTEGER           :10
  455:d=4  hl=4 l=1489 prim:     cont [ 0 ]
user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$

user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ pypykatz dpapi describe blob fuckasn1
== DPAPI_BLOB ==
version: 1
credential_guid: b'\xd0\x8c\x9d\xdf\x01\x15\xd1\x11\x8cz\x00\xc0O\xc2\x97\xeb'
masterkey_version: 1
masterkey_guid: e3cf4677-176d-4eee-ad03-ad23ca326a32
flags: FLAGS.0
description_length: 2
description: b'\x00\x00'
crypto_algorithm: ALGORITHMS.CALG_AES_256
crypto_algorithm_length: 256
salt_length: 32
salt: b"\xa4\xcbD\x18\xd0\x8b\x0e\xe3@\\\x06S\x96u1\xd8'\xf2\x10X\x9a\xef\xd9~\x15\x92\x8b\x13\x80\xef\xfdw"
HMAC_key_length: 0
HMAC_key: b''
hash_algorithm: ALGORITHMS.CALG_SHA_512
HMAC: b'{\xd0\xd4\xcf\xa3y\xe5r\xcf?\xf78\x9c\xc0\xf6&\xe2\x7f\xb6\x16\xb5T7\x83\xacAv\xcd\xef\x1b\xeb\xef'
data_length: 48
data: b'\xe1TV\xc2\x8aM~w\xba\xa7\xb2\x96\x80\xe2\xa4\xd3=~]\x7f\xe8\x1c\xd1\xb0\xe6i\xd2\x15`\x95\x95\x9fd\x9f0\x80v^\xab\x0b=\x1b\xcf\xdaUH\x88\xe7'
signature_length: 64
signature: b'\xf0\x17\xf6\xcc\xfb=%\n\x96r\xbe\x97_\x89\xb3\xacs\xb7\x0f\xaf\x8eT\xb6\x10\xd12\xe9\xc2\xf2\x950\x1dk\xf3\xef\xf4\xaa\x8cP\xcf{\xd3\x99\x0b.\xb07\x1a\xc7\xbd(9YO\x97&(u7{\x84)\x1b\xde'
hash_algorithm_length: 512
HMAC_length: 32
to_sign: b"\x01\x00\x00\x00wF\xcf\xe3m\x17\xeeN\xad\x03\xad#\xca2j2\x00\x00\x00\x00\x02\x00\x00\x00\x00\x00\x10f\x00\x00\x00\x01\x00\x00 \x00\x00\x00\xa4\xcbD\x18\xd0\x8b\x0e\xe3@\\\x06S\x96u1\xd8'\xf2\x10X\x9a\xef\xd9~\x15\x92\x8b\x13\x80\xef\xfdw\x00\x00\x00\x00\x0e\x80\x00\x00\x00\x02\x00\x00 \x00\x00\x00{\xd0\xd4\xcf\xa3y\xe5r\xcf?\xf78\x9c\xc0\xf6&\xe2\x7f\xb6\x16\xb5T7\x83\xacAv\xcd\xef\x1b\xeb\xef0\x00\x00\x00\xe1TV\xc2\x8aM~w\xba\xa7\xb2\x96\x80\xe2\xa4\xd3=~]\x7f\xe8\x1c\xd1\xb0\xe6i\xd2\x15`\x95\x95\x9fd\x9f0\x80v^\xab\x0b=\x1b\xcf\xdaUH\x88\xe7"
```

```
user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ pypykatz dpapi prekey password S-1-5-21-1165702034-2798065105-460694140-1000 'XXXX' -o admin_prekey.json
user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$

user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ pypykatz dpapi masterkey /mnt/c/Users/admin/AppData/Roaming/Microsoft/Protect/S-1-5-21-1165702034-2798065105-460694140-1000/e3cf4677-176d-4eee-ad03-ad23ca326a32 admin_prekey.json  -o e3cf4677-176d-4eee-ad03-ad23ca326a32_mkey.json

user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ cat fuckasn1 |  hexdump -ve '1/1 "%02x"'
01000000d08c9ddf0115d1118c7a00c04fc297eb010000007746cfe36d17ee4ead03ad23ca326a3200000000020000000000106600000001000020000000a4cb4418d08b0ee3405c0653967531d827f210589aefd97e15928b1380effd77000000000e80000000020000200000007bd0d4cfa379e572cf3ff7389cc0f626e27fb616b5543783ac4176cdef1bebef30000000e15456c28a4d7e77baa7b29680e2a4d33d7e5d7fe81cd1b0e669d2156095959f649f3080765eab0b3d1bcfda554888e740000000f017f6ccfb3d250a9672be975f89b3ac73b70faf8e54b610d132e9c2f295301d6bf3eff4aa8c50cf7bd3990b2eb0371ac7bd2839594f97262875377b84291bde

user@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider$ pypykatz dpapi blob e3cf4677-176d-4eee-ad03-ad23ca326a32_mkey.json 01000000d08c9ddf0115d1118c7a00c04fc297eb010000007746cfe36d17ee4ead03ad23ca326a3200000000020000000000106600000001000020000000a4cb4418d08b0ee3405c0653967531d827f210589aefd97e15928b1380effd77000000000e80000000020000200000007bd0d4cfa379e572cf3ff7389cc0f626e27fb616b5543783ac4176cdef1bebef30000000e15456c28a4d7e77baa7b29680e2a4d33d7e5d7fe81cd1b0e669d2156095959f649f3080765eab0b3d1bcfda554888e740000000f017f6ccfb3d250a9672be975f89b3ac73b70faf8e54b610d132e9c2f295301d6bf3eff4aa8c50cf7bd3990b2eb0371ac7bd2839594f97262875377b84291bde
HEX: 12639bbf2895c8dbacd2e2e5383240bd21e2eee8d39c7f5514082f87bb6dd562
```

```
root@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider# https_proxy=http://192.168.129.1:8080 pip3 install pycryptodome
root@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider# https_proxy=http://192.168.129.1:8080 pip3 install pycrypto
```


```

0:004> g
Breakpoint 3 hit
BCrypt!BCryptImportKey:
00007ff8`f7932ec0 488bc4          mov     rax,rsp
0:004> kb
 # RetAddr               : Args to Child                                                           : Call Site
00 00007ff8`e34dc023     : 00000000`0000028e 00000000`00000000 00000242`d048a400 00000000`00000000 : BCrypt!BCryptImportKey
01 00007ff8`e34daa8b     : 00000000`00000000 00000242`d048a400 00000242`d0492990 00000000`00000000 : mskeyprotect!CNG_AesKeyUnwrap+0x187
02 00007ff8`e34dac6e     : 00000000`00000000 00000242`d0487320 00000242`d0492990 00007ff8`db1a62b0 : mskeyprotect!LocalUnprotect+0x2ab
03 00007ff8`e34d70e9     : 00000242`d0487590 00000000`00000000 00000000`00000000 00000000`00000000 : mskeyprotect!SIDKeyProtKeyUnprotect+0x12a
04 00007ff8`f6d41cd3     : 00000242`d04873b0 00000242`d048b6b0 00000242`d0492990 00000000`00000000 : mskeyprotect!MsKeyProtKeyUnprotect+0x269
05 00007ff8`f6d429af     : 00000000`00000000 0000007d`0aaff910 00000000`00000000 00000000`00000000 : ncrypt!NCryptUnprotectKey+0xa3
06 00007ff8`f6d42ee0     : 00000242`d0487530 00000242`d0487530 00000242`d040d1c0 00000000`00000000 : ncrypt!I_GetContentEncryptKey+0x103
07 00007ff8`f6d43e93     : 0000007d`0aaffa20 00000000`00000000 00007ff8`db1a62b0 00000000`00000000 : ncrypt!I_OpenProtectedMessage+0xc0
08 00007ff8`db155838     : 00000000`00000000 00000000`00000000 00000242`d0493750 00007ff8`00000000 : ncrypt!NCryptUnprotectSecret+0xe3
09 00007ff8`db1557a2     : 00000242`d0507de8 00000000`00000002 00000000`00000000 00000000`0000079c : CryptoWinRT!Windows::Security::Cryptography::Core::CDataProtection_Unprotect+0x78 [onecore\ds\security\cryptoapi\ncrypt\winrt\lib\dataprotection.cpp @ 408] 
0a 00007ff8`db153f26     : 00000242`d0507d20 00000000`00000000 00007ff8`db150000 00007ff8`f9c64374 : CryptoWinRT!Windows::Security::Cryptography::Core::CAsyncOperationUnprotect::DoWork+0x32 [onecore\ds\security\cryptoapi\ncrypt\winrt\lib\dataprotection.cpp @ 170] 
0b 00007ff8`f9c7fce3     : 00007ff8`db150000 00000242`d04812c0 00000000`00000000 00000000`00000000 : CryptoWinRT!Windows::Security::Cryptography::Internal::CAsyncOperationBase<Windows::Foundation::IAsyncOperation<Windows::Storage::Streams::IBuffer *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Storage::Streams::IBuffer *>,Microsoft::WRL::AsyncOptions<-1,0,&GUID_CAUSALITY_WINDOWS_PLATFORM_ID,2> >::DoWorkStub+0x86 [onecore\ds\security\cryptoapi\ncrypt\winrt\lib\AsyncOperationBase.h @ 502] 
0c 00007ff8`f9c631ba     : 00000000`00000000 00000242`d0507d20 00007ff8`db153ea0 00000000`00000000 : ntdll!RtlpTpWorkCallback+0x173
0d 00007ff8`f8cc7614     : 00000000`00000000 00000000`00000000 00000000`00000000 00000000`00000000 : ntdll!TppWorkerThread+0x68a
0e 00007ff8`f9c626b1     : 00000000`00000000 00000000`00000000 00000000`00000000 00000000`00000000 : KERNEL32!BaseThreadInitThunk+0x14
0f 00000000`00000000     : 00000000`00000000 00000000`00000000 00000000`00000000 00000000`00000000 : ntdll!RtlUserThreadStart+0x21

0:004> dq @rsp+28
0000007d`0aaff630  00000000`00000000 0000007d`00000000
0000007d`0aaff640  00000242`d04938c0 00007ff8`00000028
0000007d`0aaff650  00000000`00000000 00000000`00000000
0000007d`0aaff660  0000007d`00000000 00000000`00000000
0000007d`0aaff670  00000242`d045dc70 00000242`d04938c0
0000007d`0aaff680  00007ff8`db1a62b0 00001747`80346ebf
0000007d`0aaff690  00007ff8`db1a62b0 00000000`00000020
0000007d`0aaff6a0  0000007d`0aaff790 0000007d`0aaff808
0:004> db 00000242`d04938c0  l 28
00000242`d04938c0  37 3b 17 bb 27 1d 28 fe-c3 83 ac 34 79 5b dd 1f  7;..'.(....4y[..
00000242`d04938d0  e8 06 97 65 3f 5c 45 95-ad f3 70 99 db ce 1a 64  ...e?\E...p....d
00000242`d04938e0  57 95 a6 df 67 14 3c f9                          W...g.<.

cette merde
373B17BB271D28FEC383AC34795BDD1FE80697653F5C4595ADF37099DBCE1A645795A6DF67143CF9

Rfc3565KeyWrapBlob
id-aes256-wrap

root@wrk:/mnt/c/Users/admin/wrk/WebAccountProvider# https_proxy=http://192.168.129.1:8080 pip3 install aes-keywrap
>>> from aes_keywrap import aes_unwrap_key
>>> key=bytes.fromhex('12639bbf2895c8dbacd2e2e5383240bd21e2eee8d39c7f5514082f87bb6dd562')
>>> cipher=bytes.fromhex('373B17BB271D28FEC383AC34795BDD1FE80697653F5C4595ADF37099DBCE1A645795A6DF67143CF9')
>>> aes_unwrap_key(key,cipher)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/usr/local/lib/python3.10/dist-packages/aes_keywrap.py", line 32, in aes_unwrap_key
    key, key_iv = aes_unwrap_key_and_iv(kek, wrapped)
  File "/usr/local/lib/python3.10/dist-packages/aes_keywrap.py", line 15, in aes_unwrap_key_and_iv
    R = [None]+[wrapped[i*8:i*8+8] for i in range(1, n+1)]
TypeError: 'float' object cannot be interpreted as an integer
>>>

zzz
https://cryptography.io/en/latest/hazmat/primitives/keywrap/


>>> from cryptography.hazmat.primitives.keywrap import aes_key_unwrap, aes_key_wrap
>>> key=bytes.fromhex('12639bbf2895c8dbacd2e2e5383240bd21e2eee8d39c7f5514082f87bb6dd562')
>>> cipher=bytes.fromhex('373B17BB271D28FEC383AC34795BDD1FE80697653F5C4595ADF37099DBCE1A645795A6DF67143CF9')
le>
TypeError: aes_key_unwrap() missing 2 required positional arguments: 'wrapping_key' and 'wrapped_key'
>>> aes_key_unwrap(key, cipher)
b'\xfdm\xad\xedr\xf7\xa2\xf4\xdc\x90u\x7fN5\x9f\xb0\x16\xd7\x0bW\xf7\x9d\x13\xdaG\xcd\xd87\xe3\xea\x1d\x88'
>>>

>>> f=open("todecrypt", 'rb')
>>> data=f.read()
>>> f.close()
>>> from Cryptodome.Cipher import AES
>>> todecrypt = data[:-16]
>>> iv=bytes.fromhex('F28D8CC51B81E2F8E1CAE425')
>>> cipher = AES.new(key, AES.MODE_GCM, iv)
>>>
>>> out=cipher.decrypt(todecrypt)
>>> out
b'\xe3\x07\x00\x00x\xda\x95U\xd9\x8e\xec\xc6\r\x1d\xc3\xc9\x07$\xdf`\x04\x06\x06\x9a\x91J{\x9e\xa2]-\xb5\xf6\x96\xba[/\x82\xf6Vk\xdf\x97 ?\xe3/u\xcf\xbd\xbe\x80\x1f\x1d\x02$\x01\xd6)\x92U \x0e\xff\xf1\xf6\xf6\xf6\xebK\x1f\xd3\xd4\x8d\xff\xfe\xfc\xac\xda\xbch>\xea"\x1e\xda\xb1\xcd\xa6\xb6\xa9\x8a&\xfd\x88\xdb\xfa\xf3\xa5u\xdb\xfc\xeb\x85\xfd/ (\x92@B\x00\xc1h\x86B\x18\x9cd\x10\x15R\x11\x14\xa3I\x040\x04\xc3#"\xfa\x9f\xf1B\xd6#\x14v\xdd\x06\xadi\xf4\xca\xad\xfd\xc8\xfa\xc10\xfc\x07;\xb4e:\x98\xd5\xfc*\xf8\xf9\xd7R\xbe\xfd!?}\xe9O\xbf\xfd\xed\xed\r\xfe`\x9c\x95Q\x02\xdfq)\xb9)\x05\xaek\x99\xe5\xbc\x99\xb2\x86\xf4\xca\xe3\xb1G\x07C\xd3L\xd1.<\xd8-\xf7\n\xc6\x91\x91\x98\x0f&gX\xe6\x9b\xf0\x10\xc4\x9f\x19\xd43HkH\x92\\\xc9\xc9k\xba\x0cL\xce\x8f\xc1j1\xb4I\xcdN\xe0a\'\xeb9\xa9\\\xd99\n\xd1\x98\xa3z\x05\x11p\xb0+\xea\n\xa1>\xe9\xe9\x85\xbeCaY\xb6r\x0c1\x04\xebS\x04\xb7.C\x15\x98\x1bc\x84&\xa3\xcf"\xc4j\xbb\x9e\x04\x96\xb8\x18\xba\xc2\x0eCm\xe4"I\xae\x0eu;\x17c\xe5\x08\xee*\x8fr\xda\xb1\x17\xddQ.\xb0\xac\xb5Y\x7fF\xbd[b\x91M\xe4\xce\xa5Sl0\x98\x96\xc0y\xechxG\x82mHc)Z\x93\x1bV]m\xa0\xd6\xf1\xbe\x9fG|\xd3*"</\x85z\xc7H?\t\x02\x91\x93\xc3\xb5n\x95\x1b"\x1c\xb8f\x96*\xda\xa8\x0eUn\x9e\xddf7l\xc4a\xf9\xfe,\xc4\x89\xb1\x94p\xd8\x1e\x9d\x10\xc8\x90(\'\xd7\x9eR\xef\x04\xb9\xa0\xe5*\xe4s\xb6@\xe3\x04\xf6\x81\xa9\x89\xf3.\x10\xd7\xa9\x81\xb5\x92\xad\xa6s\xff4\xa7Q_R\xb2\tN\x92d\x1aau\xeb\xabA3u\xb90%i\xb6\x93\xbd\xbd\xed\xb8E\t\x0e\xb0p8\xd4#:g/|\xa7Dbu\xe6C\xbc\xa5\x14w\xd0\x11Q\x98\x11@\xa6)\\\xda\xa2\xaf\xcd\xaec\x9aStK&\xd837}\x9d\xa8\xcc*6 "\x95\xba\x11\xe9\x92\x95^-:\xad\xe5p\xce\xa2gDT\x8f\x9b/\xd8\x04\x9d\xe4y?\xeb\xfb\xa3\xaf\xe8\x8b\xdbfgEF7\x06\x97<\xd20<\xe10<\xf4v\xa5\xc7"\x19\x8eR\xe4\xd8\xa2K2\xdd\xaar\x9f\x8b&\xf6N\x98v\x9c\xc1\xfaz\x8fZd\x06\x07\xe6\x91\xf5c\x94\x89D\xb4r\xd6\xe2\x14:\x01\x8c\xc8\xcb\x0c@\x87S0\x9cd\xcd/B\xeeR\x89\xe4\xad2|F}D\xfe\x88w\xe4|\xef\x13\xa3\xbf \xc1\xeb\xdby\xdd\xb8\xeb\xd6\xe3\xf2,\xe1(T\xf3\x9a\xf6\xfah\xba\xb3\xb9E\x19\x93\x03\\T\xb8,\xb43\x9b:\xe9DU\x81\xddz\x1bp4\x07\x8c\xcc\xad\x94\xca\xf5\x82\xfb^\x0f\x8d\xcby.|\x17.au6\x15\x1a\xc7k\xfdy\xd7G=\xd8\xa79We\xb3\xb7\xecr<\x85\xf8\xe8p\xb21 8\xe4\xe0\xdd&\x99%3r\xf4\xb5\xc8c\'}\x84z\xf3\xe4:4\n\xe0\xa9:\x82\x84\xefKp"\xe7\x80\xbb\x92U\x16;\x10\xec\x9ad\xa9\x16v\xd0%\xdd1\xd6L?\t\xa8,\xc4~S\xb0\xde0\xa0\r/\x18Y\xbe\xcb\xf8\x85\xf2\xa4A<\xbb\xa3\xd3NRaN\x99Q\x8f\x93#`\'\xdb\x8f\xef\xfeL\x0e\xca>\x99\x15\x91\xc1}e\xcfV\x99\x80v\x12\xcdlo$G\xa6:\xcd\xa8\x99\xa4\x82\x05\xcb\x17\x0c|K\xa1\xfc\x86\x97\xb4\xe4_\x95\xd9=\x945\xbe\xd5\xfa\xc3\xc5@z2\x0b!\x8e\xdd\x9b\xdfsq\x01Q\xf9Vn\x87N\xd1\x06\xc9?\x1f\xa9\xcf\xa5\xea\x19:\x0f\xf4\x92\\Xs\xdd\x93\x8ab\xc2\xae?!\x8a\x1cY9\x1dP9\x14\xbe\x86\xf5\x99AP\x1c!Fafd\xb5\xdc\xb8\xb5C\xa5\x99\xdc\xf0c\xca\x86\x0b\xa3/,\x02\xf9\xab\xfe\xe4p\xcdS\x93\x92z\x8cIV\xca}o\xda\xeb\x90g\xa8ar\xae~\x1c\x87\xc7rA\x93O\xb0\xa36\x9e\x0b\x0e\xce?\n\xado5B\rX\x10\xab\xe2U\xb3\x1bp\xa5n\xd2\x8e\x12\xed\xc1M\xd5\xd62,\x89\xbc\x06\xe6\xa9\xc6,\x9f\x9b\x8d\x10\xe3;\xd7\x9c\xb1\xdd\xb3k\x9b\x9b\xa0lBg\xc5/\xf8/\xbe\xfa\xf9\xa5M\x1e?^\xbc\xc5X_\xb4#|\x99o\x14\x04\x9f\xf6\x04]\x05\x0f\xb6%-\xcdy\xe6B\xa97b\xfd:gS\xb0\x8c\xe5\\!\x82}\xa2\xdf\xed\xaa\xfe\xdc\xfbg\xf3\x9d\xb6N\xdf\x1d\xcb\xd6\xdf\xbc\xf5G\xe44\xec\x15i\xaca\xf3\xbe\x95\x16\xd0\x9e\xec\xd3\x7fw7\x8a\xf2<\xda\x9b\x1d%}\xe7|].?\xa7\xba\xe3\xbe\' \xbe\xbb\xfc\xc7}\xba\xc9\xba\x03t\x8c\x7f\x98.\xd5\xa4\xc2\x13\x18\x9f/\xce\x8e\xec\xb3xpW\xedq\xf7OEx\xdb\xcf\t\xaf}\xe1\xcf\xfc\xe9<\xe6\xb2s?\xe9\x86\x08\x08\x15$v\x8f\x81w\xa4\x15i\x98\'\x179\x8fe@3\x8b\xa5\xe5\xb4^\x86\xcc\xb2[q\xfd\xde\xd9\xd7\xd7\xdc\xe8\x82\x96?\xcao\xd5\xb1\xc4P*\xa9^sK\x9b\xefW\xb0Z\xf3\x9e\x98\x82\xfd>\r\x84oJ\xa2\xc0\xcdI\xb1\xbdo\xc2`?\xfdTL\x1a\x9dFy\x0f%\x8f\xe8\x93>E\x8b$V+\x8e\xb6lB|\x0eJ\x9a\xf0\xe5Ru}\xd3\xbd\xfd\x9f\xf2\xf3\x8f\xd5\xf2\xcf\x97\t\x93\xbah\xfeS,aS\xa5\x19<\x7fd\xc3/\xaf(\x8e\xe2 #\x00\t\xa5d\x8c\xbcV\x14\rC!\x1d\xc2\x10\x1c\xc5Q\x8ceH\x1c\'\xc4\xfb\x0b\xb7\x8b\x8f\xc5\xa8\xd8\xd7\x1ck\xe1\x13PT\xd4^\xaf"\xa3=\xf9\xca\x19\x99\x14B"R\xc7\x1f\x12\x9e\xab\xbe\xf6\xe7\x0e\xbeJ\x10\x18\x8c\xc04\x8eB \xc1\x00\x84QH\x0c\xd10J@HJ\xc1(\x96\xe0aL\xc6_\xd8\xbf\xffh\xf2\xaf<\xedwH\xf8an'
>>>


gg!
>>> import zlib
>>> zlib.decompress(out,wbits=-15)
b'\x0f'


>>> zlib.decompress(out[6:],wbits=-15)
b'\x11\x00\x00\x00(\x00\x00\x00https://login.microsoftonline.com/common&\x00\x00\x00{268761a2-03f3-40df-8a8b-c3db24145b6b}O\x00\x00\x00ms-appx-web://Microsoft.AAD.BrokerPlugin/{268761a2-03f3-40df-8a8b-c3db24145b6b}\x00\x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x01\x01\xa2\x04\x00\x000.ASwAJ_ZSU8HnkECpoAvLxPHM1qJhhybzA99AiovD2yQUW2ssAGA.AgABAAAAAAD--DLA3VO7QrddgJg7WevrAgDs_wQA9P8uS_V4IQjtKCkpSJ6nPsKW2b2S4W3UEaNtNeT9Y-akkoHc-A6BZ86Cwvrl_PxAOaPANuF-BMyNd_QFvONJBrrmOgF77wS8XLislSEUwHsHepBTNSJT0HMofqL3VXdQ7nbUukSix02tv_Shy3aY1_xrecGbwdX4lWR2KmcyyLs5xMl6aLviKY47Zd__FCHawmoJX1Ez5MPkK3nKS8kxVRofX4s50HYjiFtAQJarxhpE_H-FHdWq8KY67v3kwEgufv-st2yrAm6LyE6Wtn0MkBltLqjPtsNve7n_IGGPOalXqlrMPNHiPGGuRdyoXy5Q8ES2Q50aNb9gBTDpJbFlLDa5o8JUrN1FEu127ee0kRFZMuUSPPtbXdt0VPxNwt8fQix2F1lKx6evfkVmFSoQSCSvNf6bmsxZER69dggquNyhql9TUofLJH3xA5GV7OOVEzOV3XW9sidrzkFCBipdfNQlgZCbtBY6PRcf0NwYbo1u2z4V7mhsH6dFQgBQCJ9d2AFDHA23rI_rIHMZiaCTlF7XlOZAKhbZs5p7uYqdOqT1_47ZDNOYNQhTjk0baKgm9VqbtYBgQ8OtS2U3ETv9SuPN7Sbli4XqR2C9C2OfUlJlUV_YymrnUCVU0YETalLPJ955mNjYNsN_ytugKHPqQRksIa5sSCHOr15-S5pxGPkAsC9WigcSehaNnjCp3b_0tlz_dDqk2I7u_CW7lfcS-0UP7kKiR_pdpzsmAqtE3HEcZniBVrr3nDEOfgyH5T8VGrFLUsSotGiPtfOmstSE4IRZcYZu7rJytPl6f0qlRuQkd2otFPfynGSH8pMOmAdl0EQZEO5xe-gX5k9GZWJuUzJwcXmNhU42eIPiEccUXZqCci-8gxkxzN89O7DjheZCeKL-Lr9vdTBPwydl8AapqI1JHbQg9_8g-aKY6jf--cb1OiPf7lvXCwp3Gu7x5ztfrTANvB1-ZwNjC5MVKdk8hsdfkHqqPRwrgf3OPCUNzzzVBC_ngt0SKnVU2zCZziMqoM6K_B2cKFWMRn2W8XGy36ozCtlxoAB717mhjKcBDgPnEc5yCnL4yVRmRCt-ft3uJZiD\x00\x00\x00\x00\x03\x00\x00\x00ngch\x01\x00\x00AQAAAAEAAAABAAAA0Iyd3wEV0RGMegDAT8KX6wEAAABe2vskul1ERI9+Rlm/yqjnAAAAAAIAAAAAABBmAAAAAQAAIAAAAIryl7Owan+xkQ2MjBjZ+Ux88VV9VuSJe+CZNHk/tmpCAAAAAA6AAAAAAgAAIAAAAI9nfpz2pAZzPU8neEj2O/crobRLFzCWMhYZIiaXyLdDMAAAALDILsgHSYINOF26K2dRq42+1oF90D7vHgcH29AvQMg9NkaAvyQcm+pRWtPlNEMghkAAAAA4dOJlGmwgQMuYW2wQuydPER+tr6ZPGFECudix+xErRjZeFdnN93DV37zb/9IbvGFlw53oBd6/rJedDkvlpqnp\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x03\x00\x00\x00\x00\x00\x00\x00\x01\x12\x00\x00\x00admin@ivanlef0u.fr$\x00\x00\x005352f627-e7c1-4090-a9a0-0bcbc4f1ccd6+\x00\x00\x00yFhvOlBN89Maj288boWWFAMjDlSsAe-1b7N5hG5gKZM\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00$\x00\x00\x0064010953-2d42-481c-9036-1e8034d5ac7c\x00\x00\x00\x00\x05\x00\x00\x00admin\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00'
>>>
```











# Windbg preview bundle

Just download this
`https://windbg.download.prss.microsoft.com/dbazure/prod/1-2306-12001-0/windbg.msixbundle`
