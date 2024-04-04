## Класс DB_Base

`        DB_Base();`
        `~DB_Base();`

        `DWORD TranslateMsgIndex(DWORD root);`
        `DWORD TranslateMsgIndexDel(DWORD root);`
        `DWORD AddMsgIndex(DWORD root);`
        `int DeleteMsgIndex(DWORD root);`
        `DWORD VIndexCountInDB();`

        `DWORD MessageCountInDB();`

        `int IncrementMainThreadCount();`
        `int DecrementMainThreadCount();`
        `int ReadMainThreadCount(DWORD *root);`

        `int PrintHtmlMessageBody(SMessage *mes,  char *body);`

        `char* PrintXmlMessageRoutine(DWORD num, int is_xmlfp = 0, int only_body = 0, int print_body = 1);`
        `void PrintXmlMessage(DWORD num);`
        `void PrintXmlfpMessage(DWORD num);`
        `void PrintXmlBody(DWORD num);`
        `void PrintXmlLastNumber();`
        `void PrintXmlIndexRoutine(DWORD from, DWORD to, int is_xmlfp = 0);`
        `void PrintXmlIndex(DWORD from, DWORD to);`
        `void PrintXmlfpIndex(DWORD from, DWORD to);`

        `int DB_InsertMessage(struct SMessage *mes, DWORD root, DWORD msize, char** body, DWORD CFlags, char *passw, char **banreason);`
        `int DB_ChangeMessage(DWORD viroot, SMessage* mes, char **body, DWORD CFlags, char **banreason);`
        `int PrintandCheckMessageFavsExistandInv(SProfile_UserInfo *ui, DWORD viewinv, int *updated);`

        `int DB_DeleteMessages(DWORD root);`
        `int DB_ChangeInvisibilityThreadFlag(DWORD root, int invf);`
        `int DB_ChangeRollThreadFlag(DWORD tmp);`
        `int DB_ChangeCloseThread(DWORD root, int code);`
        `int DB_PrintMessageThread(DWORD root);`
        `void DB_PrintHtmlIndex(DWORD mtc);`
        `int DB_PrintMessageBody(DWORD root);`
        `void Profile_UserName(char *name, char *tostr, DWORD reg, int doparsehtml = 1);`
        `DWORD getparent(DWORD);`
