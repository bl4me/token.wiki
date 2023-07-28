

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



# The story

I was Burping my Windows 10 VM and notice these HTTP request and response:

![image](https://github.com/bl4me/token/assets/69395474/f0296c85-cf9d-439d-aeaf-fb5334b52849)

And
![image](https://github.com/bl4me/token/assets/69395474/1fdb632a-d1e1-4684-9f8e-fcf0916d878f)


Full request:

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

Decoded content:

    {"win_ver":"10.0.19041.3155","tbidv2":"AAEGAQDKokzU4kUGlOf+6NEo6JHWNsZfGMS7+QXIXgHzbATOJ\/NWEOsGu8akOB15bFBwvofi3mkpCEQR3+DhhjkgcK0ihmW\/aJfCVOQXIuTA13K6GDKRJzjC4brzZZkWFkLzQmct57Qy5MM0xR5zSOl5Ely1ROgVjXFgno1Hbk0J4ALORunmjj\/ppmJfipmXiRoFTeT\/rV+VPbGALWGD\/D+8Q27LnQr0KrL2bMF5vzxkwSlXO3qi9nDUs3p4QtRvwpbBS0yjWqpWSekRHhQPJzpOPt48mfiOSQcNnTFt+z3Lc0qjJEc8tpURcctoai2AaEn8f6Vg0j4WFUykJDvwqDFU9t\/FAwEAAQ==","scope":"openid aza","resource":"https:\/\/officeapps.live.com","request_nonce":"AwABAAEAAAACAOz_BQD0_0FiyFmg8KfTWTEGbEuzJgZd5iLv-QM0F0UiW2vQRWaXXVxrGvkDozwpa1_sNNJ0Vq5ypDBx2UZmlgg1B91ol4EgAA","refresh_token":"0.ASwAJ_ZSU8HnkECpoAvLxPHM1qJhhybzA99AiovD2yQUW2ssAGA.AgABAAAAAAD--DLA3VO7QrddgJg7WevrAgDs_wQA9P8uS_V4IQjtKCkpSJ6nPsKW2b2S4W3UEaNtNeT9Y-akkoHc-A6BZ86Cwvrl_PxAOaPANuF-BMyNd_QFvONJBrrmOgF77wS8XLislSEUwHsHepBTNSJT0HMofqL3VXdQ7nbUukSix02tv_Shy3aY1_xrecGbwdX4lWR2KmcyyLs5xMl6aLviKY47Zd__FCHawmoJX1Ez5MPkK3nKS8kxVRofX4s50HYjiFtAQJarxhpE_H-FHdWq8KY67v3kwEgufv-st2yrAm6LyE6Wtn0MkBltLqjPtsNve7n_IGGPOalXqlrMPNHiPGGuRdyoXy5Q8ES2Q50aNb9gBTDpJbFlLDa5o8JUrN1FEu127ee0kRFZMuUSPPtbXdt0VPxNwt8fQix2F1lKx6evfkVmFSoQSCSvNf6bmsxZER69dggquNyhql9TUofLJH3xA5GV7OOVEzOV3XW9sidrzkFCBipdfNQlgZCbtBY6PRcf0NwYbo1u2z4V7mhsH6dFQgBQCJ9d2AFDHA23rI_rIHMZiaCTlF7XlOZAKhbZs5p7uYqdOqT1_47ZDNOYNQhTjk0baKgm9VqbtYBgQ8OtS2U3ETv9SuPN7Sbli4XqR2C9C2OfUlJlUV_YymrnUCVU0YETalLPJ955mNjYNsN_ytugKHPqQRksIa5sSCHOr15-S5pxGPkAsC9WigcSehaNnjCp3b_0tlz_dDqk2I7u_CW7lfcS-0UP7kKiR_pdpzsmAqtE3HEcZniBVrr3nDEOfgyH5T8VGrFLUsSotGiPtfOmstSE4IRZcYZu7rJytPl6f0qlRuQkd2otFPfynGSH8pMOmAdl0EQZEO5xe-gX5k9GZWJuUzJwcXmNhU42eIPiEccUXZqCci-8gxkxzN89O7DjheZCeKL-Lr9vdTBPwydl8AapqI1JHbQg9_8g-aKY6jf--cb1OiPf7lvXCwp3Gu7x5ztfrTANvB1-ZwNjC5MVKdk8hsdfkHqqPRwrgf3OPCUNzzzVBC_ngt0SKnVU2zCZziMqoM6K_B2cKFWMRn2W8XGy36ozCtlxoAB717mhjKcBDgPnEc5yCnL4yVRmRCt-ft3uJZiD","redirect_uri":"ms-appx-web:\/\/Microsoft.AAD.BrokerPlugin\/d3590ed6-52b3-4102-aeff-aad2292ab01c","iss":"aad:brokerplugin","grant_type":"refresh_token","client_id":"d3590ed6-52b3-4102-aeff-aad2292ab01c","aud":"login.microsoftonline.com"fQ

This VM is not AAD joined, only Office apps are using this account. Then refresh_token must come from somewhere.

After some debugging and tracing i found out those requests came from a process named BackgroundTaskHost.exe started with this command line `"C:\WINDOWS\system32\BackgroundTaskHost.exe" -ServerName:BackgroundTaskHost.WebAccountProvider`.
Most of the job is done by `C:\Windows\SystemApps\Microsoft.AAD.BrokerPlugin_cw5n1h2txyewy\AAD.core.dll` but we will talk more about it later.

Those requests are only emitted when I start an application like winword.exe or excel.exe. The process wants to get some access_token from a refresh_token but unfortunately this one is expired so it retries every time.

I spent some time tracing winword.exe. The BackgroundTaskHost.exe is start right in this callstack:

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


# Windbg preview bundle
`https://windbg.download.prss.microsoft.com/dbazure/prod/1-2306-12001-0/windbg.msixbundle`
