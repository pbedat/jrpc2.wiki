Welcome to the jrpc2 wiki!
`
func TestWat(t *testing.T) {

	b := jhttp.NewBridge(handler.Map{
		"Test": handler.New(func(ctx context.Context, ss []string) string {
			return strings.Join(ss, " ")
		}),
	}, nil)
	defer b.Close()

	hsrv := http.Server{
		Handler: b,
		Addr:    ":1234",
	}
	go hsrv.ListenAndServe()

	runtime.Gosched()

	// Set up a client using an HTTP channel, and use it to call the test
	// service exported by the bridge.

	cli := &WrappedClient{}
	cli.connect()

	var result string
	if err := cli.CallResult(context.Background(), "Test", []string{
		"full", "plate", "and", "packing", "steel",
	}, &result); err != nil {
		t.Fatalf("Call failed: %v", err)
	}

	hsrv.Close()

	if err := cli.CallResult(context.Background(), "Test", []string{
		"full", "plate", "and", "packing", "steel",
	}, &result); err == nil {
		t.Fatal("expected err")
	}

	hsrv = http.Server{
		Handler: b,
		Addr:    ":1234",
	}
	go hsrv.ListenAndServe()

	runtime.Gosched()

	if err := cli.CallResult(context.Background(), "Test", []string{
		"full", "plate", "and", "packing", "steel",
	}, &result); err != nil {
		log.Fatalf("Call after failed call failed: %v", err)
	}

	fmt.Println("Result:", result)
}

func createClient() *jrpc2.Client {
	ch := jhttp.NewChannel("http://127.0.0.1:1234", nil)
	return jrpc2.NewClient(ch, &jrpc2.ClientOptions{
		OnStop: func(err error) {
			if err != nil {

			}
		},
	})
}

type WrappedClient struct {
	*jrpc2.Client
}

func (c *WrappedClient) connect() {
	rc := retryablehttp.NewClient()
	rc.RetryWaitMin = 5 * time.Millisecond
	rc.RetryWaitMax = 100 * time.Millisecond
	rc.RetryMax = 10

	ch := jhttp.NewChannel("http://127.0.0.1:1234", &jhttp.ChannelOptions{
		Client: rc.StandardClient(),
	})

	c.Client = jrpc2.NewClient(ch, &jrpc2.ClientOptions{
		OnStop: func(err error) {
			if err != nil {
				c.connect()
			}
		},
	})
}`