# 📌 Custom Hook

## ✔️ useMe, useRecord
- `Tanstack`을 이용한 서버 상태 관리
- `zustand`를 이용한 클라이언트 상태 관리

## ✔️ useToast
- `Context API`를 이용한 토스트 기능
- `tailwindcss`, `clsx`,  `twMerge` 를 이용해 재사용 가능한 Ui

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
<details>
  <summary>useToast</summary>

```javascript
const initialValue = {
  createToast: () => {},
  deleteToast: () => {},
};

const ToastContext = createContext(initialValue);

export const useToast = () => useContext(ToastContext);

export default function ToastContextProvider({ children }) {
  const [toasts, setToasts] = useState([]);

  const value = {
    createToast: (options) => {
      setToasts((prev) => [...prev, { ...options }]);
    },
    deleteToast: (toastId) => {
      setToasts((prev) => prev.filter((toast) => toast.id !== toastId));
    },
  };

  return (
    <ToastContext.Provider value={value}>
      {children}
      <ul className="fixed bottom-6 right-6 grid grid-cols-1 gap-y-3">
        {toasts.map(({ id: toastId, title, content, time, variant }) => (
          <li key={toastId}>
            <Toast
              title={title}
              content={content}
              time={time}
              toastId={toastId}
              variant={variant}
            />
          </li>
        ))}
      </ul>
    </ToastContext.Provider>
  );
}
```
<details>
  <summary>Toast</summary>

```javascript
const ToastVariants = cva(
  `
  shadow-lg w-[320px] h-[90px] border p-6 rounded-lg text-sm cursor-pointer
  `,
  {
    variants: {
      variant: {
        default: `bg-white hover:bg-gray-50 active:bg-gray-200`,
        success: `bg-green-100 hover:bg-green-300 active:bg-green-500`,
        error: `bg-red-100 hover:bg-red-300 active:bg-red-500`,
      },
    },
    defaultVariants: {
      variant: "default",
    },
  }
);

export default function Toast({
  title,
  content,
  time = 2000,
  toastId,
  variant,
}) {
  const [visible, setVisible] = useState(true);
  const toast = useToast();

  useEffect(() => {
    setTimeout(() => {
      setTimeout(() => {
        toast.deleteToast(toastId);
      }, 500);
      setVisible(false);
    }, time);
  }, [time, toast, toastId]);

  const deleteToastHandler = () => {
    setTimeout(() => {
      toast.deleteToast(toastId);
    }, 500);
    setVisible(false);
  };

  return (
    <article
      onClick={() => deleteToastHandler()}
      className={cn(ToastVariants({ variant }), {
        "translate-x-[calc(100%+24px)]": !visible,
        "animate-slideIn": visible,
        "animate-slideOut": !visible,
      })}
    >
      <h6 className="font-semibold line-clamp-1">{title}</h6>
      <p className="line-clamp-1">{content}</p>
    </article>
  );
}
```
</details>
</details>