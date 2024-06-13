# 📌 Custom Hook

## ✔️ useMe, useRecord
- `Tanstack`을 이용한 서버 상태 관리
- `zustand`를 이용한 클라이언트 상태 관리

## 💻 Code
<details>
  <summary>useMe (유저 상태 관리를 위한 커스텀 훅)</summary>
  <br/>

```javascript
export default function useMe() {
  const queryClient = useQueryClient();
  const tokenString = localStorage.getItem("token");
  const accessToken = tokenString ? JSON.parse(tokenString) : null;

  const { isLoggedIn, logInUser, logOutUser, user } = useLoginStore(
    useShallow((state) => ({
      isLoggedIn: state.isLoggedIn,
      user: state.user,
      logInUser: state.logInUser,
      logOutUser: state.logOutUser,
    }))
  );

  const {
    data: userInfo,
  } = useQuery({
    queryKey: ["user"],
    queryFn: () => api.auth.getUserInfo(accessToken),
    enabled: !!accessToken,
    retry: false,
    refetchInterval: 1000 * 60 * 10
    refetchOnMount: false,
    refetchOnWindowFocus: false,
    refetchOnReconnect: false,
  });

  const { mutateAsync: signUp } = useMutation({
    mutationFn: (signUpUserInfo) => api.auth.signUp(signUpUserInfo),
  });

  const { mutateAsync: logIn } = useMutation({
    mutationFn: (loginUserInfo) => api.auth.logIn(loginUserInfo),
  });

  const { mutateAsync: updatedUserInfo } = useMutation({
    mutationFn: ({ accessToken, updatedUserInfo }) =>
      api.auth.updateUserInfo(accessToken, updatedUserInfo),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ["user"] }),
  });

  return {
    logIn,
    signUp,
    updatedUserInfo,
    accessToken,

    user,
    isLoggedIn,
    logInUser,
    logOutUser,
  };
}
```
</details>
<details>
  <summary>useRecord (지출 데이터 상태 관리를 위한 커스텀 훅)</summary>
  <br/>

```javascript
export default function useRecord() {
  const queryClient = useQueryClient();
  let recordDatasByMonth = [];

  const { month, selectMonth } = useRecordStore(
    useShallow((state) => ({
      month: state.month,
      selectMonth: state.selectMonth,
    }))
  );

  const { data: records, isLoading } = useQuery({
    queryKey: ["record"],
    queryFn: () => api.record.getRecords(),
  });

  const { mutateAsync: createRecord } = useMutation({
    mutationFn: (newRecordData) => api.record.createRecord(newRecordData),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ["record"] }),
  });

  const { mutateAsync: deleteRecord } = useMutation({
    mutationFn: (deletedRecordId) => api.record.deleteRecord(deletedRecordId),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ["record"] }),
  });

  const { mutateAsync: updateRecord } = useMutation({
    mutationFn: (newRecordData) => api.record.updateRecord(newRecordData),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ["record"] }),
  });

  if (records) {
    recordDatasByMonth = records.filter(
      (record) => +record.date.split("-")[1] === +month
    );
  }

  return {
    records,
    isLoading,
    createRecord,
    deleteRecord,
    updateRecord,
    month,
    selectMonth,
    recordDatasByMonth,
  };
}
```
</details>