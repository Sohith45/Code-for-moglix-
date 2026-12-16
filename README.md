# Code-for-moglix-
def longest_valid_parentheses(s):
    st = [-1]
    m = 0

    for i in range(len(s)):
        if s[i] == '(':
            st.append(i)
        else:
            st.pop()

            if not st:
                st.append(i)
            else:
                m = max(m, i - st[-1])

    return m


s = input().strip()
print(longest_valid_parentheses(s))
