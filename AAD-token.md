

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
