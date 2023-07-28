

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

I spent some time tracing winword.exe. The BackgroundTaskHost.exe is started inside this trace, from the `windows.security.authentication.web.core.Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TrySilent` function:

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



Here is the code of `Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::DoWork` function:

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


It can be sum up with these calls (to be clear the module is `C:\Windows\SystemApps\Microsoft.AAD.BrokerPlugin_cw5n1h2txyewy\AAD.core.dll`):
1. Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryCache
1. indows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryExtension
1. Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TrySilent
1. Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TryUi
1. Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::WriteTokenResponseCache

Basically find and access_token from one the possible location where they are stored and then write it down in the cache.

Ok but what if we need to get a access_token from a refresh_token in an active way. From my understanding it's the `Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::TrySilent` function job. It will ask a third party helper to retrieve this access_token.


The TrySilent code:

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


`Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::InitializeTokenBrokerInternal` is calling `Windows::Internal::Security::Authentication::TokenBroker::CreateTokenBrokerInternalStatics`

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

The important function here is RoGetActivationFactory where and WINRT object is instanciated (yay).

The ACID name is "Windows.Internal.Security.Authentication.Web.TokenBrokerInternal"
The interface is 07650A66-66EA-489D-AA90-0DABC75F3567 Windows::Internal::Security::Authentication::Web::ITokenBrokerInternalStatics

![image](https://github.com/bl4me/token/assets/69395474/3a983936-116f-4c62-baa1-5def97a9e227)


The proxy DLL is `C:\Windows\System32\OneCoreCommonProxyStub.dll`

![image](https://github.com/bl4me/token/assets/69395474/4e167909-d2f8-4ad7-835d-709d57ac6855)

If we load it with "Open proxy DLL" in [Oleview .NET](https://github.com/tyranid/oleviewdotnet) we can retrieve the interface definitions:

![image](https://github.com/bl4me/token/assets/69395474/9f02593a-82e8-4535-8431-040428fe28db)

Note for later, `c:\windows\system32\TokenBroker`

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



1. Proc6 is Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetTokenSilently
2. Proc7 is Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetSecureInputParameters
3. Proc8 is Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::ReportBackgroundCompletion
...



# Windbg preview bundle

Just download this
`https://windbg.download.prss.microsoft.com/dbazure/prod/1-2306-12001-0/windbg.msixbundle`
