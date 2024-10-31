## 아동급식카드 가맹점 기반 지도 표시 및 검색
- 서울시 아동급식카드 가맹점 정보 데이터셋을 기반으로 데이터를 가공하여 supabase에 삽입 (62.4K rows)
- 카카오맵 API를 활용해 지도 표시 및 장소 검색
- 지도 검색 모달을 지도 위에 띄워 사용자가 검색할 수 있도록 제공
- 카카오맵 API의 마커 기능을 활용해 가맹점 매장 위치를 표시, 최적화를 위해 클러스터 기능 활용
- 가맹점 매장 마커를 클릭 시 매장 정보를 보여주는 모달이 띄워지며 후원자에겐 점주 등록하기 버튼 표시
- 점주가 본인이 등록한 매장의 정보 모달을 열었을 경우 점주 해제 버튼 표시
- 지도 로딩 실패시 홈화면 이동

### Code
<details>
  <summary>지도 및 마커 표시</summary>

  ```javascript

  useEffect(() => {
    if (!window.kakao) {
      const id = crypto.randomUUID();
      const title = "지도 로딩 실패";
      const content = "지도를 찾을 수 없습니다.\n홈페이지로 이동됩니다";
      const type = "fail";
      const toast: ToastType = {
        id,
        title,
        content,
        type,
      };
      addToast(toast);
      return router.replace("/");
    }

    window.kakao.maps.load(async () => {
      let mapLevel = 2;

      let mapCenter =
        !location.error && location.loaded
          ? {
              lat: location.coordinates!.lat,
              lng: location.coordinates!.lng,
            }
          : { lat: 33.450701, lng: 126.570667 };
      const isSelectedStore =
        currentStore && !isNaN(currentStore?.lat) && !isNaN(currentStore.lng);

      if (isSelectedStore) {
        mapLevel = 0;
        mapCenter = { lat: currentStore.lat, lng: currentStore.lng };
      }

      const center = new window.kakao.maps.LatLng(mapCenter.lat, mapCenter.lng);
      const options = {
        center,
        level: mapLevel,
      };
      const map = new window.kakao.maps.Map(mapRef.current, options);

      const cluster = new kakao.maps.MarkerClusterer({
        map,
        markers: [],
        gridSize: 100,
        averageCenter: true,
        minLevel: 3,
        disableClickZoom: true,
      });

      window.kakao.maps.event.addListener(
        map,
        "bounds_changed",
        async function () {
          const bounds = map.getBounds();

          const swLatLng = bounds.getSouthWest();
          const neLatLng = bounds.getNorthEast();

          if (isNaN(swLatLng.La) || isNaN(swLatLng.Ma))
            return console.log("map is undefined");
          if (isNaN(neLatLng.La) || isNaN(neLatLng.Ma)) return;

          const requestData = {
            swLatLng,
            neLatLng,
          };
          clientApi.storeData
            .getStoreDatasBySwLatLngAndNeLatLng(requestData)
            .then((res) => {
              cluster.clear();
              res?.forEach((data) => {
                const storeData = {
                  ...data,
                  isRegisted: true,
                };
                createMarker(storeData, cluster, true);
              });
            });
        }
      );

      const bounds = map.getBounds();

      const swLatLng = bounds.getSouthWest();
      const neLatLng = bounds.getNorthEast();

      if (isNaN(swLatLng.La) || isNaN(swLatLng.Ma))
        return console.log("map is undefined");
      if (isNaN(neLatLng.La) || isNaN(neLatLng.Ma)) return;

      const requestData = {
        swLatLng,
        neLatLng,
      };
      clientApi.storeData
        .getStoreDatasBySwLatLngAndNeLatLng(requestData)
        .then((res) => {
          if (res.length === 0) return console.log("storeData is ", res.length);
          if (isSelectedStore) {
            console.log("show selected store");
            const storeData = res?.find(
              (store) =>
                Math.floor(store.lat) === Math.floor(currentStore.lat) &&
                Math.floor(store.lng) === Math.floor(currentStore.lng) &&
                store.brandName === currentStore.brandName
            );

            let selectedStore: CurrentStore = {
              address: currentStore.address,
              brandName: currentStore.brandName,
              lat: currentStore.lat,
              lng: currentStore.lng,
              createdAt: currentStore.createdAt,
              phoneNumber: currentStore.phoneNumber,
              storeId: currentStore.storeId,
              storeType: currentStore.storeType,
              isRegisted: false,
            };
            if (storeData) {
              selectedStore = {
                address: storeData.address,
                brandName: storeData.brandName,
                lat: storeData.lat,
                lng: storeData.lng,
                createdAt: storeData.createdAt,
                phoneNumber: storeData.createdAt,
                storeId: storeData.storeId,
                storeType: storeData.storeType,
                isRegisted: true,
              };
            }
            cluster.clear();
            createMarker(selectedStore, cluster, !!storeData);

            return;
          }
          cluster.clear();
          return res?.forEach((data) => {
            const storeData = {
              ...data,
              isRegisted: true,
            };
            createMarker(storeData, cluster, true);
          });
        });

      return () => {
        window.kakao.maps.event.removeListener(map, "bounds_changed");
      };
    });
  }, [location, currentStore]);
  ```
</details>

### Views
<details>
  <summary>지도 페이지</summary>

  ![지도 페이지](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/FreeMeals/storemap.png)
</details>

## 가맹점 점주의 무상식사 지원
- 점주인 경우 Header에 무상식사 지원하기 버튼 표시
- 무상식사 지원 버튼 클릭시 무상식사 생성 모달 표시
- 무상식사 생성 폼에는 자신이 등록한 매장을 select로 선택 가능
- 무상식사 지원글 생성시 홈화면 사이드바에 표시 (최대 3개)
- 사이드바에 표시되는 무상식사 제공글의 하단에 매장위치 보기 버튼 표시, 클릭 시 매장 위치(지도페이지)로 이동

### Code
<details>
  <summary>무상식사 생성</summary>
 
  ```javascript

type freeMealFormEvent = {
  storeId: HTMLFormElement;
  date: HTMLFormElement;
  time: HTMLFormElement;
  maxServingCount: HTMLFormElement;
};
type FreeMealFormEvent = CustomFormEvent<freeMealFormEvent>;

type InitialErrMsgs = {
  storeId: string | null;
  date: string | null;
  time: string | null;
  maxServingCount: string | null;
};
const initialErrMsgs: InitialErrMsgs = {
  storeId: null,
  date: null,
  time: null,
  maxServingCount: null,
};
function useCreateFreeMealForm() {
  const queryClient = useQueryClient();
  const [errorMsgs, setErrorMsgs] = useState<InitialErrMsgs>(initialErrMsgs);
  const sponsor = useAuthStore((state) => state.currentUser);
  const setActiveModal = useModalStore((state) => state.setActiveModal);
  const addToast = useToastStore((state) => state.addToast);

  const { data: stores, isLoading } = useQuery({
    queryKey: ["storeOwners", { sponsorId: sponsor?.userId }],
    queryFn: () => {
      if (!sponsor) return;
      return clientApi.storeOwners.getStoreByUserId(sponsor?.userId!);
    },
  });
  const { mutate: insertFreeMeal } = useMutation({
    mutationFn: (insertData: TablesInsert<"freeMeals">) =>
      clientApi.freeMeals.insertFreeMeals(insertData),
    onSuccess: (...arg) => {
      queryClient.invalidateQueries({ queryKey: ["freeMeals"] });
      console.log("success: ", arg);
      const toast: ToastType = {
        id: crypto.randomUUID(),
        title: "무상식사 공지 업로드 성공",
        content: "무상식사 공지가 업로드에 성공하였습니다",
        type: "success",
      };
      addToast(toast);
      setActiveModal(null);
    },
    onError: (...arg) => {
      console.log("error: ", arg);
      const toast: ToastType = {
        id: crypto.randomUUID(),
        title: "무상식사 공지 업로드 실패",
        content: "무상식사 공지가 업로드에 실패하였습니다",
        type: "fail",
      };
      addToast(toast);
    },
  });

  const handleSubmitCreateFreeMeal: ComponentProps<"form">["onSubmit"] = (
    e: FreeMealFormEvent
  ) => {
    e.preventDefault();

    setErrorMsgs(initialErrMsgs);

    if (!sponsor?.userId) return;

    const storeId = e.target.storeId.value;
    const date = e.target.date.value;
    const time = e.target.time.value;
    const maxServingCount = e.target.maxServingCount.value;

    if (date.length === 0) return throwErrorMsgs("date", "날짜를 지정해주세요");
    if (time.length === 0) return throwErrorMsgs("time", "시간을 지정해주세요");

    const day = dayjs(`${date} ${time}`);
    const now = dayjs();
    if (!day.isAfter(now))
      return throwErrorMsgs("date", "작성된 시점보다 이후여야 합니다");
    if (!storeId || storeId.length === 0)
      return throwErrorMsgs("storeId", "매장명을 작성해주세요");
    if (maxServingCount <= 0)
      return throwErrorMsgs(
        "maxServingCount",
        "수용 인원을 1명 이상 작성해주세요"
      );
    const freeMealDate = day.format("YYYY-MM-DD HH:mm");

    const insertFreeMealData = {
      sponsorId: sponsor.userId,
      storeId,
      freeMealDate,
      maxServingCount,
    };
    insertFreeMeal(insertFreeMealData);
  };

  const throwErrorMsgs = (target: string, message: string) => {
    setErrorMsgs((prevErrMsgs) => ({
      ...prevErrMsgs,
      [target]: message,
    }));
  };

  return {
    isLoading,
    errorMsgs,
    stores,
    handleSubmitCreateFreeMeal,
  };
}

export default useCreateFreeMealForm;

  ```
</details>

### Views
<details>
  <summary>무상식사 지원 폼 모달</summary>

  ![무상식사 지원 폼 모달](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/FreeMeals/createFreeMeal.png)
</details>

<details>
  <summary>무상식사 지원글</summary>

  ![무상식사 지원글](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/FreeMeals/FreeMeals.png)
</details>