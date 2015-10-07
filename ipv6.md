# 클라 소스(connect 까지)

## IPV4

```
SOCKET s = socket( AF_INET, SOCK_STREAM, 0 );

sockaddr_in addr_in;
addr_in.sin_family      = AF_INET6;
addr_in.sin_addr.s_addr = inet_addr( "192.168.0.224" );
addr_in.sin_port        = htons( 7000 );

// inet_addr 대신에 아래 inet_pton 으로 ipv6 처리하듯이 처리 가능
// inet_pton( AF_INET, "192.168.0.224", (void*)( &addr_in.sin_addr ) );


connect( s, (sockaddr*)( &addr_in ), sizeof( addr_in ) );
```

## IPV6
```
SOCKET s = socket( AF_INET6, SOCK_STREAM, 0 );

sockaddr_in6 addr_in6;
addr_in6.sin6_family   = AF_INET6;
addr_in6.sin6_port     = htons( 7000 );
addr_in6.sin6_flowinfo = 0;
inet_pton( AF_INET6, "3ffe:ffff:0:f101::1", (void*)( &addr_in6.sin6_addr ) );

connect( s, (sockaddr*)( &addr_in6 ), sizeof( addr_in ) );
```

## 둘다 지원할려면
```
    struct sockaddr_in addr;
    struct sockaddr_in6 *addr6;
    struct addrinfo hints;
    struct addrinfo *result, *rp;
    struct if_nameindex *ifidx;

    int sockfd=-1;

    memset(&hints, 0x00, sizeof(struct addrinfo));

    hints.ai_flags = AI_PASSIVE;
    hints.ai_family = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;

    if( getaddrinfo(argv[1], argv[2], &hints, &result) != 0 )
    {
        perror("getaddrinfo");
        return 1;
    }   

    for(rp = result ; rp != NULL; rp=rp->ai_next)
    {   
        if(rp->ai_family == AF_INET)
        {       
            if( (sockfd = socket(AF_INET, SOCK_STREAM, 0)) < 0 )
            {           
                perror("socket error");
                return 1;
            }
            printf("IPv4\n");
            connect(sockfd, rp->ai_addr, rp->ai_addrlen);
            break;
        }
        else if(rp->ai_family == AF_INET6)
        {
            if( (sockfd = socket(AF_INET6, SOCK_STREAM, 0)) < 0 )
            {
                perror("socket error");
                return 1;
            }
            ifidx = if_nameindex();
            // 바로 이부분
            while(ifidx->if_name != NULL)
            {
                addr6 = (struct sockaddr_in6 *)rp->ai_addr;
                addr6->sin6_scope_id = ifidx->if_index;
                if((sockfd = connect(sockfd, (struct sockaddr *)addr6, rp->ai_addrlen)) >= 0)
                {
                    printf("socket created\n");
                    break;
                }
            }
        }
    }
 ```

# 서버 소스(accept 까지)

## ipv4
```
SOCKET s = socket( AF_INET, SOCK_STREAM, 0 );
sockaddr_in sin;
sin6.sin_family     = AF_INET6;
sin.sin_port        = htons( 7000 );
sin.sin_addr.s_addr = inet_addr( "0" );

bind( s, (sockaddr*)( &sin ), sizeof( sin ) );
listen( s, 8 );

sockaddr_in cin;
int size = sizeof( cin );
SOCKET clientSocket = accept( s, (sockaddr*)( &cin ), (socklen_t*)( &size );
```

## ipv6
```
SOCKET s = socket( AF_INET6, SOCK_STREAM, 0 );
sockaddr_in6 sin6;
sin6.sin6_family   = AF_INET6;
sin6.sin6_flowinfo = 0;
sin6.sin6_port     = htons( 7000 );
sin6.sin6_addr     = in6addr_any;

bind( s, (sockaddr*)( &sin6 ), sizeof( sin6 ) );
listen( s, 8 );

sockaddr_in6 cin6;
int size = sizeof( cin6 );
SOCKET clientSocket = accept( s, (sockaddr*)( &cin6 ), (socklen_t*)( &size );
```